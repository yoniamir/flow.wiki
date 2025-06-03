Flows, Operations, and States all have a set of predicate methods to describe their current status.

### Flows

| Status | Description |
| --- | --- |
| `pending?` | `#trigger` not called. |
| `triggered?` | `#trigger` was called. |
| `failed?` | Some operation failed. |
| `success?` | All operations succeeded. |

### Operations

| Status | Description |
| --- | --- |
| `executed?` | `#execute` was called. |
| `failed?` | Execution failed. |
| `success?` | Execution succeeded. |

### States

| Status | Description |
| --- | --- |
| `validated?` | `#vaild?` returned true. |