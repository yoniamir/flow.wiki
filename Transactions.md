![Flow Transactions](transaction.png)

Flow features a callback driven approach to wrap business logic within database transaction.

Both **Flows** and **Operations** can be wrapped with a transaction.

### Around a Flow

Flows where no operation should be persisted unless all are successful should use a transaction.

```ruby
class ExampleFlow < ApplicationFlow
  wrap_in_transaction

  operations OperationOne, OperationTwo, OperationThree
end
```

### Around an Operation

Operations which modify several persisted objects together should use a transaction.

```ruby
class OperationTwo < ApplicationFlow
  wrap_in_transaction

  def behavior
    # do a thing
  end
end
```
