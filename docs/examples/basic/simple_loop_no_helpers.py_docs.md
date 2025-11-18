# simple_loop_no_helpers.py

**Path:** `examples/basic/simple_loop_no_helpers.py`
**Type:** PY File
**Size:** 611 bytes (0.60 KB)
**Lines:** 28

## Overview

No description available.

## File Metadata

- **Filename:** simple_loop_no_helpers.py
- **Extension:** .py
- **Size:** 611 bytes
- **Lines of Code:** 28
- **Path:** `examples/basic/simple_loop_no_helpers.py`

## Source Code

```py
from swarm import Swarm, Agent

client = Swarm()

my_agent = Agent(
    name="Agent",
    instructions="You are a helpful agent.",
)


def pretty_print_messages(messages):
    for message in messages:
        if message["content"] is None:
            continue
        print(f"{message['sender']}: {message['content']}")


messages = []
agent = my_agent
while True:
    user_input = input("> ")
    messages.append({"role": "user", "content": user_input})

    response = client.run(agent=agent, messages=messages)
    messages = response.messages
    agent = response.agent
    pretty_print_messages(messages)

```


## Python Code Analysis

### Imports

- `swarm import Swarm, Agent`

### Functions

- **pretty_print_messages**(messages)


## Related Files

### Files in Same Directory

- [agent_handoff.py](./agent_handoff.py_docs.md)
- [bare_minimum.py](./bare_minimum.py_docs.md)
- [README.md](./README.md_docs.md)
- [function_calling.py](./function_calling.py_docs.md)
- [context_variables.py](./context_variables.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/basic/simple_loop_no_helpers.py`

