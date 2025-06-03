# Welcome to the Flow Wiki

**Flow** is a powerful Ruby on Rails gem that provides a [SOLID](https://en.wikipedia.org/wiki/SOLID) implementation of the [Command Pattern](https://en.wikipedia.org/wiki/Command_pattern). It helps you write modular, reusable, and maintainable business logic by encapsulating your application's operations into organized, testable objects.

## 🚀 Quick Start

If you're new to Flow, start with the [Getting Started](Getting-Started) guide to install the gem and create your first Flow.

## 📚 Documentation Guide

This wiki is organized to take you from beginner to advanced usage. **We recommend reading the documentation in this order:**

### 🎯 Core Concepts (Start Here)
| Page | Description | Why Read This |
|------|-------------|---------------|
| **[Getting Started](Getting-Started)** | Installation, setup, and your first Flow | Essential first step - get Flow running in your project |
| **[Flows](Flows)** | Understanding Flows - the main orchestration objects | Core concept - learn how Flows coordinate operations |
| **[Operations](Operations)** | Building Operations - the individual business logic units | Core concept - where your actual business logic lives |
| **[States](States)** | Managing State - data flow between operations | Core concept - how data moves through your Flow |

### 🛠️ Advanced Features
| Page | Description | When to Read |
|------|-------------|--------------|
| **[Errors](Errors)** | Error handling, exceptions, and failure management | After basics - essential for production code |
| **[Transactions](Transactions)** | Database transactions and rollback strategies | When you need data consistency |
| **[Statuses](Statuses)** | Status management and flow control | For complex workflows with multiple states |

### 🧪 Development & Testing
| Page | Description | When to Read |
|------|-------------|--------------|
| **[Testing](Testing)** | How to test Flows, Operations, and States | Essential for any production usage |
| **[Utilities](Utilities)** | Helper methods, callbacks, memoization, and logging | When you need advanced features |

### 🏗️ Advanced Topics
| Page | Description | When to Read |
|------|-------------|--------------|
| **[Inheritance](Inheritance)** | Inheritance patterns and code reuse | For complex applications with shared logic |
| **[Contributing](Contributing)** | How to contribute to the Flow gem | If you want to help improve Flow |

## 🎯 What You'll Learn

By following this guide, you'll master:

- **Organizing Business Logic**: Move complex operations out of controllers and models
- **Building Reusable Components**: Create operations that can be shared across your application
- **Managing Data Flow**: Handle input, output, and state transformations cleanly
- **Error Handling**: Implement robust error handling and recovery strategies
- **Testing Strategies**: Write comprehensive tests for your business logic
- **Advanced Patterns**: Use inheritance, transactions, and utilities effectively

## 💡 Key Benefits of Flow

- **🏗️ Modular Architecture**: Break complex business logic into manageable pieces
- **🔄 Reusability**: Share operations across different parts of your application
- **🧪 Testability**: Easy to unit test individual operations and integration test flows
- **📖 Readability**: Self-documenting code that clearly expresses business intent
- **🛡️ Reliability**: Built-in error handling and transaction support
- **⚡ Performance**: Efficient execution with optional memoization and caching

## 🤝 Getting Help

- **Start with [Getting Started](Getting-Started)** if you're new to Flow
- **Check [Testing](Testing)** for examples of how Flow should be used
- **Review [Errors](Errors)** if you're having issues with error handling
- **Look at [Operations](Operations)** for detailed examples of business logic

## 📖 Quick Reference

### Essential Classes
- **Flow**: Orchestrates a sequence of operations
- **Operation**: Contains individual business logic
- **State**: Manages data flow between operations

### Key Methods
- `Flow.trigger(...)` - Execute a flow with initial data
- `Operation#execute` - Run an individual operation
- `State#input`, `State#output` - Manage data flow

---

**Ready to get started?** Head over to [Getting Started](Getting-Started) to install Flow and create your first business logic workflow!
