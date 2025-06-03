Flow offers a number of utilities which allow you to tap into and extend it's functionality.

### Callbacks

Flows, Operations, and States all make use of [ActiveSupport::Callbacks](https://api.rubyonrails.org/classes/ActiveSupport/Callbacks.html) to compose advanced functionality.

```ruby
class TakeBottlesDown < ApplicationOperation
  set_callback(:execute, :before) { bottle_count_term }
  set_callback(:execute, :after) { state.output.push("You take #{bottle_count_term} down.") }
  
  def bottle_count_term
    return "it" if state.bottles.number_on_the_wall == 1
    return "one" if state.taking_down_one?

    state.number_to_take_down
  end
end
```

Please consult the `ActiveSupport::Callbacks` documentation for guidance on how to use them.

The callbacks which are available on each class are:

| Class Name | Callbacks | Fired When... |
| --- | --- | --- |
| Flow | `:initialize` | When a new flow is being constructed. |
| Flow | `:trigger` | When `#trigger` is called on a flow. |
| Flow | `:flux` | When `#trigger` is called on a flow. |
| State | `:initialize` | When a new state is being constructed. |
| Operation | `:execute` | When `#execute` is called. |
| Operation | `:behavior` | When `#execute` is called. |
| Operation | `:failure` | When any type of error occurs. |
| Operation | `$problem` | When an error of type $problem occurs. |

### Memoization

Flow includes the very awesome [ShortCircuIt](https://github.com/Freshly/spicerack/tree/develop/short_circu_it) gem.

To leverage it, just add `memoize :method_name` to your Flows, Operations, or States.

```ruby
class TakeBottlesDown < ApplicationOperation
  def bottle_count_term
    return "it" if state.bottles.number_on_the_wall == 1
    return "one" if state.taking_down_one?

    state.number_to_take_down
  end
  memoize :bottle_count_term
end
```

Consult the documentation for `ShorCircuIt` for more info on how to use it.

### Logging

Flow includes the [Technologic](https://github.com/Freshly/spicerack/tree/develop/technologic) gem.

The gems adds methods to Flows, Operations, and States which share names with log levels.

| Level | Used For |
| --- | --- |
| `debug` | Extra data; usually off in production. |
| `info` | Standard data you always want to have. |
| `warn` | Unexpected (but not exceptional) data. |
| `error` | Exceptional cases representing issues. |
| `fatal` | Highly actionable and critical issues. |

```ruby
class ExampleOperation < ApplicationOperation
  def behavior
    warn(:nothing_to_do, { empty_object: obj }) and return if obj.empty? 
    
    debug(:doing_a_thing)
    
    results = do_thing
    
    log(:did_a_thing, results: results)
  end
end
```

Flows and States come with automated out-of-the-box logging.

The following is an example of what is logged without any extra log lines:

```
I, [2019-03-06T12:31:06.008329 #25951]  INFO -- : {:event=>"trigger_started.CalculateWorksheetsFlow"}
I, [2019-03-06T12:31:06.008551 #25951]  INFO -- : {:event=>"execute_started.AssignCommitsToWorksheet"}
I, [2019-03-06T12:31:07.402005 #25951]  INFO -- : {:event=>"execute_finished.AssignCommitsToWorksheet", :duration=>1.393346}
I, [2019-03-06T12:31:07.402217 #25951]  INFO -- : {:event=>"execute_started.AssignCommentsToWorksheet"}
I, [2019-03-06T12:31:07.438144 #25951]  INFO -- : {:event=>"execute_finished.AssignCommentsToWorksheet"}
I, [2019-03-06T12:31:07.438235 #25951]  INFO -- : {:event=>"trigger_finished.CalculateWorksheetsFlow", :duration=>1.429788}
```

Consult the documentation for `Technologic` for more info on how to use it.