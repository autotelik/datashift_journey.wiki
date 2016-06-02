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