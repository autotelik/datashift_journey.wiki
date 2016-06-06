This guide will take you though adding a journey plan to an existing set of forms and views

In `config/initializers/datashift_journey.rb`

Set the model :

```ruby
DatashiftJourney.journey_plan_class = "FloodRiskEngine::Enrollment"
```

Set the location of the partials

```ruby
DatashiftJourney::Configuration.configure do |config|
  config.partial_location = "flood_risk_engine/enrollments/steps"
end
```

Define the Journey - best practice ??? in initializer or decorator ?

Initializer `config/initializers/journey_planner.rb`

```ruby
DatashiftJourney::Journey::MachineBuilder.build(initial: :add_exemptions) do

  sequence [:add_exemptions, :check_exemptions,  :grid_reference]

  split_on_equality( :user_type,
                     "payment_card",    # Create helper method on Checkout to return card type from Payment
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

Mount the engine in your config/routes.rb file

```ruby
Rails.application.routes.draw do
 ...
  mount DatashiftJourney::Engine => "/dj"
...
end
```

Ensure your model has a state column


Create a start point or page

```ruby
<%= link_to 'Start now', datashift_journey.new_journey_plan_path %>
```