# conversation.py

**Path:** `examples/customer_service_streaming/src/swarm/conversation.py`
**Type:** PY File
**Size:** 849 bytes (0.83 KB)
**Lines:** 27

## Overview

No description available.

## File Metadata

- **Filename:** conversation.py
- **Extension:** .py
- **Size:** 849 bytes
- **Lines of Code:** 27
- **Path:** `examples/customer_service_streaming/src/swarm/conversation.py`

## Source Code

```py
class Conversation:
    def __init__(self):
        self.history = []  # Stores all messages, tool calls, and outputs
        self.current_messages = []  # Stores messages of the current interaction
        self.summary = None

    def add_tool_call(self, tool_call):
        self.history.append(tool_call)

    def add_output(self, output):
        self.history.append(output)

    def summarize(self):
        # Implement summarization logic here
        self.summary = "Summary of the conversation"

    def get_summary(self):
        if not self.summary:
            self.summarize()
        return self.summary

    def clear_current_messages(self):
        self.current_messages = []

    def __repr__(self):
        return f"Conversation(History: {len(self.history)}, Current Messages: {len(self.current_messages)}, Summary: {self.summary})"

```


## Python Code Analysis

### Classes

- **Conversation**

### Functions

- **__init__**(self)
- **add_tool_call**(self, tool_call)
- **add_output**(self, output)
- **summarize**(self)
- **get_summary**(self)
- **clear_current_messages**(self)
- **__repr__**(self)


## Related Files

### Files in Same Directory

- [tool.py](./tool.py_docs.md)
- [assistants.py](./assistants.py_docs.md)
- [swarm.py](./swarm.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/src/swarm/conversation.py`

