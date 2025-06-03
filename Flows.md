A **Flow** is a collection of procedurally executed **Operations** sharing a common **State**.

All Flows should be named with the `Flow` suffix (ex: `FooFlow`).

```ruby
class ChargeFlow < ApplicationFlow
  operations CreateCharge,
             SubmitCharge
end
```

The `operations` are an ordered list of the behaviors which are executed with (and possibly change) the Flow's state.

Flows accept input representing the arguments and options which define the initial state.

```ruby
ChargeFlow.trigger(order: order, user: current_user)
```

Triggering a Flow executes all its operations in sequential order if **and only if** it has a valid state.

When `#trigger` is called on a Flow, `#execute` is called on Operations sequentially in their given order (referred to as a **flux**).

Unless otherwise specified a **Flow** assumes its state class shares a common name.

Ex: `FooBarBazFlow` assumes there is a defined `FooBarBazState`.

If you want to customize this behavior, define the state class explicitly:

```ruby
class ExampleFlow < ApplicationFlow
  def self.state_class
    MyCoolState
  end
end
```

If you *already have* an instance of a state class that you want to execute a Flow on, you can simply pass it directly to trigger:

```ruby
state_instance = ExampleState.new(...)

ChargeFlow.trigger(order: order, user: current_user)
```

Next: [Operations](Operations)