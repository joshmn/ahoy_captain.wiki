# Goals and Funnels

Goals and Funnels are useful tools for tracking events. 

## 
Goals allow you to track specific events `Ahoy::Event#name` and their counts. 

Goals are managed in your AhoyCaptain initializer. A practical example of using Goals is as follows:

```ruby
AhoyCaptain.configure do |config|
  config.goal :appointment_created do
    label "Appointment Created"
    event "$appointment.created"
  end

  config.goal :appointment_updated do
    label "Appointment Updated"
    event "$appointment.updated"
  end
end
```

## Funnels

Funnels are groups of Goals. They are also managed in your initializer. A practical example is as follows:

```ruby
AhoyCaptain.configure do |config|
  config.goal :appointment_created do
    label "Appointment Created"
    event "$appointment.created"
  end

  config.goal :appointment_updated do
    label "Appointment Updated"
    event "$appointment.updated"
  end

  config.funnel "Appointments" do
    goal :appointment_created
    goal :appointment_updated
  end
end
```