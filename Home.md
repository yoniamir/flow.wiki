# Flow Framework

![Flow Basics](flow.png)

Flow is a business logic framework that encourages the separation of business logic into Operations and Flows. Operations are responsible for performing individual tasks while Flows orchestrate operations together.

## Table of Contents

### Core Concepts
- **[Getting Started](Getting-Started)** - Installation and basic setup instructions
- **[Flows](Flows)** - Orchestrate operations and manage business logic flow
- **[Operations](Operations)** - Individual business logic components with accessors
- **[States](States)** - Manage input, output, and derivative data with validations

### Advanced Features
- **[Errors](Errors)** - Exception handling, failures, and callback events
- **[Transactions](Transactions)** - Wrap flows and operations in database transactions
- **[Statuses](Statuses)** - Track and manage operation status codes
- **[Inheritance](Inheritance)** - Extend and customize flows and operations

### Development & Testing
- **[Testing](Testing)** - Comprehensive testing setup for flows, operations, and states
- **[Utilities](Utilities)** - Callbacks, memoization, and logging utilities

### Advanced Topics
- **[Contributing](Contributing)** - Development guidelines and contribution process

## Key Benefits

**🏗️ Structure** - Separates business logic from controllers and models
**🔄 Reusability** - Operations can be shared across multiple flows
**🧪 Testability** - Each operation and flow can be tested in isolation
**📊 Transparency** - Clear visibility into business process execution
**⚡ Performance** - Built-in memoization and optimization features

## Quick Reference

```ruby
# Define an operation
class CreateUser < FlowBase
  state :name, :email

  def execute
    User.create!(name: name, email: email)
  end
end

# Use in a flow
class UserRegistrationFlow < FlowBase
  state :user_params

  def execute
    run CreateUser, user_params
    run SendWelcomeEmail, email: state.user.email
  end
end
```

## Getting Started

1. **[Install](Getting-Started#installation)** - Add to your Gemfile and configure
2. **[Learn Flows](Flows)** - Understand how to orchestrate business logic
3. **[Create Operations](Operations)** - Build reusable business logic components
4. **[Manage State](States)** - Handle data flow and validation
5. **[Add Testing](Testing)** - Set up comprehensive test coverage

---

*Ready to build better business logic? Start with the [Getting Started](Getting-Started) guide!*
