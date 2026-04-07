* Some actions should run every time (e.g., formatting code after each change).
* Claude operates in a workflow loop, deciding when to call tools and repeating steps as needed.
* Hooks are scripts that run before or after tool execution.
* Use hooks for deterministic tasks like security checks, logging, and formatting.


```md
CLAUDE CODE
     |
     v
+------------------------+
|     Session Start      |
+------------------------+
           |
           v
+------------------------+
| User Prompt Submission |
+------------------------+
           |
           v

      +----------------------+
      |    Agentic Loop      |
      |                      |
      |  +--------------+    |
      |  | PreToolUse   |----+-------> [logger.py]
      |  +--------------+    |-------> [blocker.py]
      |          |           |
      |          v           |
      |  +--------------+    |
      |  | Tool         |    |
      |  | Execution    |    |
      |  +--------------+    |
      |          |           |
      |          v           |
      |  +--------------+    |-------> [format.py]
      |  | PostToolUse  |----+-------> [validator.py]
      |  +--------------+    |
      |          |           |
      |          v           |
      |  +--------------+    |
      |  | Task         |    |
      |  | Completed    |    |
      |  +--------------+    |
      +----------------------+
           |
           v
+------------------------+
|          STOP          |
+------------------------+
```
