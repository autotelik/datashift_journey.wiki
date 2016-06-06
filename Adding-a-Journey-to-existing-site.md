This guide will take you though adding a journey plan to an existing set of forms and views

In `config/initializers/datashift_journey.rb`

Set the model :

```ruby
DatashiftJourney.journey_plan_class = "FloodRiskEngine::Enrollment"
```

### Define the Journey

The journey is defined using a state machine. You have full access to code transitions and events as normal, but also have access to some high level helpers, to define sequences of states, that represent the possible paths through your site. These helpers automatically generate back and next transitions, which allow the controller to manage the implementation of the user journey for you.

The simplest journey would be a simple linear sequence of states.

Complex branching is possible, and a user's answers can be used to drive which path they visit.

Branches can be recombined later.

Initializer `config/initializers/journey_planner.rb`

```ruby
DatashiftJourney::Journey::MachineBuilder.build(initial: :add_exemptions) do

  sequence [:add_exemptions, :check_exemptions,  :grid_reference]

  split_on_equality( :user_type,
                     "org_type",    # method on Enrollment to return  type from Organisation
                     [:local_authority, :limited_company],
                     ['local_authority', 'limited_company'])

  split_sequence :limited_company, [:limited_company_number, :limited_company_name]

  split_sequence :local_authority do
    [
      :local_authority,
      :local_authority_address,
      :correspondence_contact_name,
      :correspondence_contact_telephone,
      :correspondence_contact_email,
      :correspondence_contact_address,
      :correspondence_contact_postcode
    ]

    sequence [:check_your_answers, :declaration, :confirmation ]
  end

end
```

* Mount the engine in your config/routes.rb file

```ruby
Rails.application.routes.draw do
 ...
  mount DatashiftJourney::Engine => "/dj"
...
end
```

* Ensure your model has a state column

Migration

* Create a start point or page

```ruby
<%= link_to 'Start now', datashift_journey.new_journey_plan_path %>
```

## Configuration

You can configure many aspects via standard Rails style configuration block

```ruby
DatashiftJourney::Configuration.configure do |config|
end
```

### Forms and Partials

The controller expects to find a one to one mapping between a state and an associated form and partial

So for example, for the state add_exemptions, we expect to use a form called `AddExemptionsForm`

Sometimes no Form is required to support the view, in which case you can either globally set the systenm to 
ALWAYS use 'DatashiftJourney::NullForm'  when no associated form found.

```ruby
DatashiftJourney::Configuration.configure do |config|
  config.use_null_form_when_no_form = true
end
```

Alternatively, specify a list of states for which a NullForm should be used

```ruby
DatashiftJourney::Configuration.configure do |config|
  config.null_form_list = [:some_state, :another_null_state]
end
```

If your forms are name spaced you can tell where datashift to look via the module name

```ruby
DatashiftJourney::Configuration.configure do |config|
  config.forms_module_name = "FloodRiskEngine::Steps"
end
```

Align underlying model

In : `app/decorators/forms/base_form_decorator.rb`

```ruby
DatashiftJourney::BaseForm .class_eval do
    alias :journey_plan :enrollment
end
```

Set the location of the partials, expected one per form/state

```ruby
DatashiftJourney::Configuration.configure do |config|
  config.partial_location = "flood_risk_engine/enrollments/steps"
end
```