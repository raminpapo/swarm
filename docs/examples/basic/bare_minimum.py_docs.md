# bare_minimum.py

**Path:** `examples/basic/bare_minimum.py`
**Type:** PY File
**Size:** 274 bytes (0.27 KB)
**Lines:** 14

## Overview

No description available.

## File Metadata

- **Filename:** bare_minimum.py
- **Extension:** .py
- **Size:** 274 bytes
- **Lines of Code:** 14
- **Path:** `examples/basic/bare_minimum.py`

## Source Code

```py
from swarm import Swarm, Agent

client = Swarm()

agent = Agent(
    name="Agent",
    instructions="You are a helpful agent.",
)

messages = [{"role": "user", "content": "Hi!"}]
response = client.run(agent=agent, messages=messages)

print(response.messages[-1]["content"])

```


## Python Code Analysis

### Imports

- `swarm import Swarm, Agent`


## Related Files

### Files in Same Directory

- [agent_handoff.py](./agent_handoff.py_docs.md)
- [simple_loop_no_helpers.py](./simple_loop_no_helpers.py_docs.md)
- [README.md](./README.md_docs.md)
- [function_calling.py](./function_calling.py_docs.md)
- [context_variables.py](./context_variables.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/basic/bare_minimum.py`

