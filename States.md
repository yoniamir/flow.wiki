A **State** is an aggregation of input and derived data.

All States should be named with the `State` suffix (ex: `FooState`).

```ruby
class ChargeState < ApplicationState
  argument :order
  argument :user

  option :payment_method

  output :charge
end
```

#### Input

A state accepts input represented by **arguments** and **options** which initialize it.

**Arguments** describe the input required to define the initial state.

If any arguments are missing, an `ArgumentError` is raised.

```ruby
class ExampleFlow < ApplicationFlow; end
class ExampleState < ApplicationState
  argument :foo
  argument :bar
end

ExampleFlow.trigger # => ArgumentError (Missing arguments: foo, bar)
ExampleFlow.trigger(foo: :foo) # => ArgumentError (Missing argument: bar)
ExampleFlow.trigger(foo: :foo, bar: :bar) # => #<ExampleFlow:0x00007ff7b7d92ae0 ...>
```

By default, nil is a valid argument:

```ruby
ExampleFlow.trigger(foo: nil, bar: nil) # => #<ExampleFlow:0x10007ff7b7d92ae0 ...>
```

If you want to require a non-nil value for your argument, set the `allow_nil` option (`true` by default):

```ruby
class ExampleState < ApplicationState
  argument :foo
  argument :bar, allow_nil: false
end

ExampleFlow.trigger(foo: nil, bar: nil) # => ArgumentError (Missing argument: bar)
```

**Options** describes input that may be provided to define or override the initial state.

Options can optionally define a default value.

If no default is specified, the value will be `nil`.

If the default value is static, it can be specified in the class definition.

If the default value is dynamic, you may provide a block to compute the default value.

⚠️‍ **Heads Up**: The default value blocks **DO NOT** provide access to the state or its other variables!

```ruby
class ExampleFlow < ApplicationFlow; end
class ExampleState < ApplicationState
  option :attribution_source
  option(:favorite_color) { SecureRandom.hex(3) }
  option :favorite_foods, default: %w[pizza ice_cream gluten]
end

result = ExampleFlow.trigger(favorite_foods: %w[avocado hummus nutritional_yeast])
state = result.state

state.attribution_source # => nil
state.favorite_color # => "1a1f1e"
state.favorite_foods # => ["avocado", "hummus" ,"nutritional_yeast"]
```

#### Output

Output data is created by Operations during runtime and CANNOT be validated or provided as part of the input. It can only be written once the state has been validated successfully, otherwise, an error is raised.

```ruby
class ExampleState < ApplicationState
  argument :name
  
  validates :name, length: { minimum: 3 }
  output :foo
end

state = ExampleState.new(name: "fe")
state.foo # => raises Flow::State::Errors::NotValidated
state.foo = :something # => raises Flow::State::Errors::NotValidated

state.valid? # => false
state.foo # => raises Flow::State::Errors::NotValidated
state.foo = :something # => raises Flow::State::Errors::NotValidated

state.name = "fefifofum"
state.valid? # => true
state.foo # => nil
state.foo = :something # => :something
state.outputs.foo # :something
```

Outputs can optionally define a default value.

If no default is specified, the value will be `nil`.

If the default value is static, it can be specified in the class definition.

If the default value is dynamic, you may provide a block to compute the default value.

⚠️‍ **Heads Up**: The default value blocks **DO NOT** provide access to the state or its other variables!

```ruby
class ExampleState < ApplicationState
  output :story, default: []
end

class AskAQuestion < ApplicationOperation
  def behavior
    state.story << "Bah Bah, Black Sheep. Have you any wool?"
  end
end

class GiveAnAnswer < ApplicationOperation
  def behavior
    state.story << "Yes sir, yes sir! Three bags full!"
  end
end

class ExampleFlow < ApplicationFlow
  operations AskAQuestion, GiveAnAnswer
end

result = ExampleFlow.trigger
result.outputs.story.join("\n")
# Bah Bah, Black Sheep. Have you any wool?
# Yes sir, yes sir! Three bags full!
```

If you are creating something in your operation it's usually best practice to use [Transactions](States) on either the Flow or Operation.

🙅‍ *Don't Make This Mistake*: Output is meant to capture data generated at runtime. Do not define data that COULD have been fetched in a standard state method into output:

```ruby
class BadState < ApplicationState
  argument :foo
  output :bar
end

class BadOperation < ApplicationOperation
  def behavior
    state.foo = Bar.where(foo: foo)
  end
end
```

Instead, always define data retrieval within the state and use the output for created/generated data:

```ruby
class GoodState < ApplicationState
  argument :foo
  
  output :gaz
  
  def bar
    Bar.where(foo: foo)
  end
  memoize :bar
end

class GoodOperation < ApplicationOperation
  def behavior
    state.gaz = Gaz.create!(name: foo.name, count: bar.count)
  end
end
```

🚨 *Don't Make This Mistake Either*: You may feel you want to "combine" some of you input data so it shows up in the output hash. **Well don't!** Output narrowly refers to a specific type of runtime-created data. It's **not** some kind "result" hash. (Technically, it's not even a hash at all, it's a [Struct](https://ruby-doc.org/core-2.6.2/Struct.html)!)

If you want to define explicit results payload, do so explicitly:

```ruby
class GoodState < ApplicationState
  argument :foo
  option :bar, default: :nar
  output :gaz
  
  def results
    outputs.to_h.dup.merge(foo: foo, bar: bar)
  end
end
```

#### Derivative Data

States provide you with a clear place to put any logic related to the pre-processing of data.

They also can help give developers a clear picture of how your data fits together:

```ruby
class ExampleState < ApplicationState
  argument :user

  def most_actionable_order
    editable_orders.order(ship_date: :desc).first
  end
  
  private

  def editable_orders
    user.orders.unshipped.paid
  end
end
```

#### State Concerns

The architecture of each Flow having its state introduces a code reuse constraint.

Consider the following example:

```ruby
class MyExampleState < ApplicationState
  argument :user
  
  def most_actionable_order
    editable_orders.order(ship_date: :desc).first
  end
  
  private
  
  def editable_orders
    user.orders.unshipped.paid
  end
end

class MyOtherExampleState < ApplicationState
  argument :user
  
  def least_actionable_order
    editable_orders.order(ship_date: :desc).last
  end
  
  private
  
  def editable_orders
    user.orders.unshipped.paid
  end
end
```

The recommended way to share common code between your states is by using concerns.

For example, we could create `app/states/concerns/actionable_user_orders.rb`:

```ruby
module ActionableUserOrders
  extend ActiveSupport::Concern
  
  included do
    argument :user
  end
  
  private

  def orders_by_ship_data
    editable_orders.order(ship_date: :desc)
  end
  
  def editable_orders
    user.orders.unshipped.paid
  end
end
```

Then your states become nice and clean:

```ruby
class MyExampleState < ApplicationState
  include ActionableUserOrders
  
  def most_actionable_order
    orders_by_ship_data.first
  end
end

class MyOtherExampleState < ApplicationState
  include ActionableUserOrders
  
  def least_actionable_order
    orders_by_ship_data.last
  end
end
```

#### Validations

States are ActiveModels which means they have access to [ActiveModel::Validations](https://api.rubyonrails.org/classes/ActiveModel/Validations.html).

It is considered a best practice to write validations in your states.

Flows that have an invalid state will NOT execute any Operations, so it is inherently the safest and clearest way to proactively communicate about missed expectations.

💁‍ **Pro Tip**: There is a `trigger!` method on Flows that will raise certain errors that are normally silenced. Invalid states are one such example!

```ruby
class ExampleFlow < ApplicationFlow; end
class ExampleState < ApplicationState
  argument :first_name
  
  validates :first_name, length: { minimum: 2 }
end

ExampleFlow.trigger!(first_name: "a") # => raises Flow::Errors::StateInvalid

result = ExampleFlow.trigger(first_name: "a")
result.success? # => false
result.failed? # => false
result.triggered? # => false
result.state.errors.messages # => {:first_name=>["is too short (minimum is 2 characters)"]}
```