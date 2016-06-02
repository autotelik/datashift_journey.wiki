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