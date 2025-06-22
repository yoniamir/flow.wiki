# Flow Gem Documentation

This file contains comprehensive Flow gem documentation for reference.
This is NOT a flow-gem-docs.md file - it's just documentation you can reference when needed.

## Flow Gem Overview

Flow is a business logic framework that separates concerns into:
- **Operations**: Individual business logic components
- **Flows**: Orchestrate operations together
- **States**: Manage input, output, and derivative data with validations

### Key Benefits
- 🏗️ Structure - Separates business logic from controllers and models
- 🔄 Reusability - Operations can be shared across multiple flows
- 🧪 Testability - Each operation and flow can be tested in isolation
- 📊 Transparency - Clear visibility into business process execution
- ⚡ Performance - Built-in memoization and optimization features

## Installation & Setup

```ruby
# Gemfile
gem "flow"
```

```bash
bundle install
rails generate flow:install
```

### Generators
- `rails generate flow SyncSubscriptionStatus` - Creates flow directory with flow.rb, state.rb, and specs
- `rails generate flow:operation SyncSubscriptionStatus::SyncUsersInBatches` - Creates operation and spec
- `rails generate flow:state SyncSubscriptionStatus::State` - Creates state and spec

## Flows

**Definition**: A Flow is a collection of procedurally executed Operations sharing a common State.

**Directory Structure**: All files relevant to a flow should be in the root directory of the folder named after the flow:
```
app/flows/sync_subscription_status/
├── flow.rb
├── state.rb
├── sync_users_in_batches.rb
└── update_expired_subscriptions.rb
```

**Modular Structure**: Flows are organized as modules with nested classes:
```ruby
# app/flows/sync_subscription_status/flow.rb
module SyncSubscriptionStatus
  class Flow < ApplicationFlow
    operations SyncUsersInBatches,
               UpdateExpiredSubscriptions
  end
end
```

**State Structure**: States are also module-scoped:
```ruby
# app/flows/sync_subscription_status/state.rb
module SyncSubscriptionStatus
  class State < ApplicationState
    argument :batch_size
    argument :force_sync
    argument :single_user

    output :synced_count
    output :error_count
    output :total_users
  end
end
```

**Operations Structure**: Operations live in the same module namespace:
```ruby
# app/flows/sync_subscription_status/sync_users_in_batches.rb
module SyncSubscriptionStatus
  class SyncUsersInBatches < ApplicationOperation
    state_reader :batch_size, :single_user
    state_writer :synced_count, :total_users

    def behavior
      # operation logic
    end
  end
end
```

**Triggering**: Use the module::Flow pattern:
```ruby
result = SyncSubscriptionStatus::Flow.trigger(
  batch_size: 100,
  force_sync: false,
  single_user: nil
)
```

**Key Points**:
- Operations execute sequentially in order
- All operations must have valid state to execute
- Flow automatically finds State class in same module
- All related files live in the same directory
- Use module namespacing for organization

## Operations

**Definition**: An Operation is a service object executed with a State.

**Naming**: Do NOT use `Operation` suffix; name them what they do!

**Module Structure**: Operations live within the same module as their flow:
```ruby
# app/flows/sync_subscription_status/sync_users_in_batches.rb
module SyncSubscriptionStatus
  class SyncUsersInBatches < ApplicationOperation
    state_reader :batch_size, :single_user
    state_writer :synced_count, :total_users

    def behavior
      users = single_user ? [single_user] : User.where(needs_sync: true)

      users.in_batches(of: batch_size) do |batch|
        # sync logic here
        state.synced_count += batch.count
      end

      state.total_users = users.count
    end
  end
end
```

**State Accessors**:
- `state_reader :foo` - Only reads data, should not alter it
- `state_writer :bar` - Writes to output fields, use `state.bar = value`
- `state_accessor :baz` - Both reads and writes, preferred over separate reader/writer

**⚠️ IMPORTANT: Avoid Deprecated Direct State Access**

**❌ OLD WAY (causes deprecation warnings):**
```ruby
class BadOperation < ApplicationOperation
  def behavior
    # Reading from state - DEPRECATED
    if state.user_id
      # Writing to state - DEPRECATED
      state.token = generate_token(state.user_id)
    end
  end
end
```

**✅ NEW WAY (proper approach):**
```ruby
class GoodOperation < ApplicationOperation
  # Declare what you read from state
  state_reader :user_id

  # Declare what you write to state
  state_writer :token

  def behavior
    # No 'state.' prefix for reading
    if user_id
      # Keep 'state.' prefix for writing
      state.token = generate_token(user_id)
    end
  end
end
```

**Standalone Usage**:
```ruby
operation = ExampleOperation.new(OpenStruct.new(first_name: "Eric"))
operation.execute
operation.executed? # => true
```

**Performance**: Use `memoize :method_name` for expensive operations

## States

**Definition**: A State is an aggregation of input and derived data.

**Module Structure**: States are scoped within the same module as their flow:
```ruby
# app/flows/sync_subscription_status/state.rb
module SyncSubscriptionStatus
  class State < ApplicationState
    # Required input arguments
    argument :batch_size
    argument :force_sync
    argument :single_user

    # Output attributes for results
    output :synced_count
    output :error_count
    output :total_users
    output :expired_count

    # Legacy attributes (kept for backwards compatibility)
    output :stripe_customer
    output :stripe_subscriptions
    output :stop_flow
  end
end
```

**Input Types**:
- **Arguments**: Required input, raises ArgumentError if missing
- **Options**: Optional input with optional default values

**Arguments Example**:
```ruby
class ExampleState < ApplicationState
  argument :foo
  argument :bar, allow_nil: false  # Requires non-nil value
end
```

**Options Example**:
```ruby
class ExampleState < ApplicationState
  option :attribution_source
  option(:favorite_color) { SecureRandom.hex(3) }  # Dynamic default
  option :favorite_foods, default: %w[pizza ice_cream]  # Static default
end
```

**Output Rules**:
- Created by Operations during runtime
- Cannot be validated or provided as input
- Can only be written after state validation
- Use for runtime-created data, not data retrieval

**Best Practices**:
- Use arguments for required data
- Use options for optional configuration
- Use output for runtime-generated data only
- Define data retrieval in state methods, not output
- Use memoization for expensive state methods

## Error Handling

**Error Types**:
- **Failures**: Expected problems, handled gracefully
- **Exceptions**: Unexpected problems, can be handled reactively

**Defining Failures**:
```ruby
class PassBottlesAround < ApplicationOperation
  failure :too_generous

  def behavior
    too_generous_failure! if state.number_to_take_down >= 4
  end
end
```

**Failures with Data**:
```ruby
too_generous_failure!(disappointment_level: :high)

# Access in result
result.failed_operation.operation_failure.details.disappointment_level
```

**Conditional Failures**:
```ruby
class PassBottlesAround < ApplicationOperation
  failure :too_dangerous, if: -> { state.bottle_of == "tequila" }
  failure :not_dangerous_enough, unless: :drink_dangerous?
end
```

**Exception Handling**:
```ruby
class ExampleOperation < ApplicationOperation
  handle_error RuntimeError, problem: :something_bad_happened
  handle_error ActiveRecord::RecordInvalid

  # With custom handler
  handle_error RuntimeError, with: :handle_some_error
end
```

**Callback Events**:
```ruby
class OperationOne < ApplicationOperation
  failure :too_greedy

  on_too_greedy_failure do
    SlackClient.send_message(:engineering, "Someone's being too greedy!")
  end

  on_failure do  # Generic failure handler
    EngineeringMailer.on_runtime_error(self.class.name)
  end
end
```

## Transactions

**Description**: Callback driven approach to wrap business logic within database transactions

**Around a Flow**:
```ruby
class ExampleFlow < ApplicationFlow
  wrap_in_transaction

  operations OperationOne, OperationTwo, OperationThree
end
```

**Around an Operation**:
```ruby
class OperationTwo < ApplicationOperation
  wrap_in_transaction

  def behavior
    # do a thing
  end
end
```

**When to Use**:
- Flows: When no operation should persist unless all succeed
- Operations: When modifying several persisted objects together

## Testing

**Required Dependencies**:
```ruby
group :test do
  gem 'rspec-rails'
  gem 'shoulda-matchers'
  gem 'factory_bot_rails' # optional
end
```

**Configuration**: Add to `spec/rails_helper.rb`:
```ruby
require "flow/spec_helper"
```

**Available Matchers**:
- `define_argument`, `define_option`, `define_output`
- `define_failure`, `handle_error`, `use_operations`
- `wrap_in_transaction`, `have_on_state`, `access_state`
- `read_state`, `write_state`

**Flow Test Template**:
```ruby
RSpec.describe FooFlow, type: :flow do
  subject(:flow) { described_class.new(**input) }

  let(:input) { {} }

  it { is_expected.to inherit_from ApplicationFlow }
  it { is_expected.to use_operations ExampleOperation }

  describe "#trigger" do
    subject(:trigger) { flow.trigger! }
    # Test implementation
  end
end
```

**Operation Test Template**:
```ruby
RSpec.describe CreateFoo, type: :operation do
  subject(:operation) { described_class.new(state) }

  let(:state) { example_state_class.new(**state_input).tap(&:validate) }
  let(:example_state_class) do
    Class.new(ApplicationState) do
      argument :foo
      output :bar
    end
  end
  let(:state_input) { { foo: "test" } }

  it { is_expected.to inherit_from ApplicationOperation }
  it { is_expected.to read_state :foo }
  it { is_expected.to write_state :bar }

  describe "#execute" do
    subject(:execute) { operation.execute }
    # Test implementation
  end
end
```

**Testing Best Practices**:
- Test flows with integration tests
- Test operations with unit tests (no mocking)
- Create minimal example states for operation tests
- Use arguments in test states, avoid options
- Use `execute` (not `execute!`) in tests to check failures

## Status Methods

**Flow Statuses**:
- `pending?` - trigger not called
- `triggered?` - trigger was called
- `failed?` - Some operation failed
- `success?` - All operations succeeded

**Operation Statuses**:
- `executed?` - execute was called
- `failed?` - Execution failed
- `success?` - Execution succeeded

**State Statuses**:
- `validated?` - valid? returned true

**Usage Example**:
```ruby
result = SyncSubscriptionStatus::Flow.trigger(
  batch_size: 100,
  force_sync: false,
  single_user: nil
)

if result.success?
  puts "Sync completed successfully!"
  puts "Synced: #{result.outputs.synced_count} users"
  puts "Total: #{result.outputs.total_users} users"
elsif result.failed?
  puts "Sync failed: #{result.failed_operation.operation_failure.problem}"
end
```

## Common Patterns

**Complete Flow Example**:
```ruby
# Directory: app/flows/user_registration/

# app/flows/user_registration/flow.rb
module UserRegistration
  class Flow < ApplicationFlow
    operations CreateUser,
               SendWelcomeEmail,
               TrackSignup
  end
end

# Trigger with:
result = UserRegistration::Flow.trigger(
  user_params: { name: "John", email: "john@example.com" },
  send_welcome: true
)
```

**Operation with Validation**:
```ruby
# app/flows/user_registration/create_user.rb
module UserRegistration
  class CreateUser < ApplicationOperation
    state_reader :user_params
    state_writer :user

    failure :invalid_user_data

    def behavior
      invalid_user_data_failure! unless valid_input?

      state.user = User.create!(user_params)
    end

    private

    def valid_input?
      user_params[:name].present? &&
      user_params[:email].present? &&
      user_params[:email].include?("@")
    end
  end
end
```

**State with Multiple Arguments**:
```ruby
# app/flows/user_registration/state.rb
module UserRegistration
  class State < ApplicationState
    argument :user_params

    option :send_welcome, default: true
    option :track_analytics, default: false

    output :user
    output :welcome_email_sent
    output :analytics_tracked

    def name
      user_params[:name]
    end

    def email
      user_params[:email]
    end

    def display_name
      name.present? ? name : email.split("@").first
    end
    memoize :display_name
  end
end
```

## Best Practices

**Directory Organization**:
- Create a dedicated directory for each flow: `app/flows/flow_name/`
- Keep all related files (flow, state, operations) in the same directory
- Use module namespacing to avoid conflicts
- Name the directory with snake_case, module with PascalCase

**Flows**:
- Use module::Flow pattern for organization
- Keep flows focused on orchestration, not implementation
- Use transactions when all operations must succeed together
- Consider flow as the entry point to business logic

**Operations**:
- Name operations by what they do, not with 'Operation' suffix
- Place operations in the same module as their flow
- Use state accessors to declare input/output explicitly (avoid deprecated direct state access)
- Prefer state_accessor over separate reader/writer when both needed
- Handle expected failures gracefully with failure definitions
- Use memoization for expensive computations

**States**:
- Use module::State pattern within the flow's module
- Use arguments for required data, options for optional data
- Use output only for runtime-generated data
- Define data retrieval methods in state, not output
- Add validations to ensure data integrity
- Use memoization for expensive derived data

**Error Handling**:
- Use failures for expected problems
- Use exception handling for unexpected problems
- Provide clear failure messages with context
- Use callback events for monitoring and alerting
- Test both success and failure scenarios

## Common Issues & Solutions

**Flow Issues**:
- **Flow not triggering**: Ensure all required arguments are provided
- **Operations not executing**: Check that state is valid before execution
- **Wrong state class**: Define custom state_class method if needed
- **Operations in wrong order**: Operations execute sequentially as listed

**Operation Issues**:
- **Can't access state data**: Declare state_reader/state_writer/state_accessor
- **Deprecation warnings**: Stop using direct state access, use state accessors instead
- **State validation errors**: Ensure state is valid before operation execution
- **Operation not executing**: Check for early returns or failures
- **Failures not working**: Ensure failure is defined in operation class

**State Issues**:
- **Missing arguments error**: Ensure all required arguments are provided
- **Can't access output**: State must be validated before accessing output
- **Validation not working**: Check validation syntax and requirements
- **Data not persisting**: Use output for runtime data, not retrieval

**Testing Issues**:
- **Tests failing**: Ensure test state has all required arguments
- **Matchers not working**: Add `require 'flow/spec_helper'` to rails_helper
- **Can't test failures**: Use `execute` instead of `execute!` in tests
- **State issues in tests**: Create minimal example state classes

## When working with Flow gem code:

1. **Always follow naming conventions**: FlowSuffix, no OperationSuffix, StateSuffix
2. **Use appropriate state accessors**: Be explicit about what you read/write
3. **Handle errors gracefully**: Use failures for expected problems
4. **Write comprehensive tests**: Test each component in isolation
5. **Use transactions appropriately**: When all operations must succeed together
6. **Follow the patterns**: Use the established patterns for consistency
