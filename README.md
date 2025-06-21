# Flow Gem MCP Server

This is a Model Context Protocol (MCP) server that provides comprehensive documentation and guidance for the [Flow gem](https://github.com/flow-framework/flow) - a Ruby business logic framework that separates concerns into Operations and Flows.

## What is Flow?

Flow is a business logic framework that encourages the separation of business logic into **Operations** and **Flows**:

- **Operations** are responsible for performing individual tasks
- **Flows** orchestrate operations together
- **States** manage input, output, and derivative data with validations

## MCP Server Features

This MCP server provides the following tools to help you work with the Flow gem:

### 🔍 Available Tools

1. **`get_flow_overview`** - Get an overview of the Flow gem including benefits and core concepts
2. **`get_installation_guide`** - Get installation and setup instructions
3. **`search_flow_concept`** - Search for specific concepts (flows, operations, states, errors, testing, etc.)
4. **`get_code_examples`** - Get practical code examples for common patterns
5. **`get_best_practices`** - Get best practices and guidelines for effective usage
6. **`debug_flow_issue`** - Get help debugging common Flow gem issues

### 📚 Concepts Covered

- **Flows** - Orchestrating business logic
- **Operations** - Individual business logic components
- **States** - Managing data flow and validation
- **Errors** - Exception handling and failures
- **Transactions** - Database transaction management
- **Testing** - Comprehensive testing strategies
- **Patterns** - Common implementation patterns

## Installation & Setup

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Make the Server Executable

```bash
chmod +x mcp-flow-gem-docs.py
```

### 3. Configure in Cursor

Add the MCP server configuration to your Cursor settings. The exact location depends on your setup, but typically you'll add this to your MCP configuration:

```json
{
  "mcpServers": {
    "flow-gem-docs": {
      "command": "python3",
      "args": ["/path/to/mcp-flow-gem-docs.py"],
      "env": {}
    }
  }
}
```

### 4. Test the Server

You can test the server manually:

```bash
python3 mcp-flow-gem-docs.py
```

## Usage Examples

Once configured, you can ask Cursor questions about the Flow gem and it will use this MCP server to provide detailed, accurate information:

### Example Queries

- *"How do I get started with the Flow gem?"*
- *"Show me how to create a Flow with operations"*
- *"What are the best practices for testing Flow operations?"*
- *"How do I handle errors in Flow operations?"*
- *"Help me debug why my Flow isn't executing"*

### Tool Usage

The MCP server provides structured access to Flow gem documentation:

```python
# Get overview
get_flow_overview()

# Search specific concepts
search_flow_concept(concept="operations")
search_flow_concept(concept="states")
search_flow_concept(concept="testing")

# Get code examples
get_code_examples(pattern="basic_flow")
get_code_examples(pattern="operation_with_validation")

# Get best practices
get_best_practices(area="operations")
get_best_practices(area="testing")

# Debug issues
debug_flow_issue(
    issue="My operation isn't accessing state data",
    component="operation"
)
```

## Documentation Source

This MCP server is built from the comprehensive Flow gem wiki documentation, including:

- Installation and setup guides
- Core concept explanations
- Code examples and patterns
- Best practices and guidelines
- Testing strategies
- Error handling approaches
- Performance optimization tips

## Benefits for Development

Using this MCP server with Cursor provides:

### 🎯 **Contextual Help**
- Get specific guidance based on your current code context
- Understand Flow gem concepts as you work

### 📋 **Code Generation**
- Generate properly structured Flow classes
- Create operations following best practices
- Set up comprehensive test suites

### 🐛 **Debugging Support**
- Identify common issues quickly
- Get targeted solutions for specific problems
- Understand error messages and failures

### 🚀 **Best Practices**
- Learn recommended patterns and approaches
- Avoid common pitfalls and mistakes
- Write maintainable, testable business logic

## Example Flow Structure

Here's what well-structured Flow gem code looks like:

```ruby
# State - manages input/output data
class UserRegistrationState < ApplicationState
  argument :user_params
  option :send_welcome_email, default: true

  output :user
  output :welcome_email_sent

  validates :user_params, presence: true
end

# Operations - individual business logic
class CreateUser < ApplicationOperation
  state_reader :user_params
  state_writer :user

  failure :invalid_user_data

  def behavior
    invalid_user_data_failure! unless valid_user_params?

    state.user = User.create!(user_params)
  end

  private

  def valid_user_params?
    user_params[:email].present? && user_params[:name].present?
  end
end

class SendWelcomeEmail < ApplicationOperation
  state_reader :user, :send_welcome_email
  state_writer :welcome_email_sent

  def behavior
    return unless send_welcome_email

    UserMailer.welcome(user).deliver_now
    state.welcome_email_sent = true
  end
end

# Flow - orchestrates operations
class UserRegistrationFlow < ApplicationFlow
  operations CreateUser,
             SendWelcomeEmail
end

# Usage
result = UserRegistrationFlow.trigger(
  user_params: { name: "John Doe", email: "john@example.com" }
)

if result.success?
  puts "User created: #{result.outputs.user.email}"
else
  puts "Registration failed: #{result.failed_operation.operation_failure.problem}"
end
```

## Contributing

This MCP server is designed to be a comprehensive resource for Flow gem development. The documentation is extracted from the official Flow gem wiki and structured for easy programmatic access.

If you find gaps in the documentation or have suggestions for improvement, please contribute to the original Flow gem documentation or submit issues/PRs to this MCP server.

## License

This MCP server is provided as-is for educational and development purposes. Please refer to the Flow gem's license for usage of the Flow framework itself.
