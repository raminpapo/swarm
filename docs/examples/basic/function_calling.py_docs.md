# function_calling.py

**Path:** `examples/basic/function_calling.py`
**Type:** PY File
**Size:** 400 bytes (0.39 KB)
**Lines:** 20

## Overview

No description available.

## File Metadata

- **Filename:** function_calling.py
- **Extension:** .py
- **Size:** 400 bytes
- **Lines of Code:** 20
- **Path:** `examples/basic/function_calling.py`

## Source Code

```py
from swarm import Swarm, Agent

client = Swarm()


def get_weather(location) -> str:
    return "{'temp':67, 'unit':'F'}"


agent = Agent(
    name="Agent",
    instructions="You are a helpful agent.",
    functions=[get_weather],
)

messages = [{"role": "user", "content": "What's the weather in NYC?"}]

response = client.run(agent=agent, messages=messages)
print(response.messages[-1]["content"])

```


## Python Code Analysis

### Imports

- `swarm import Swarm, Agent`

### Functions

- **get_weather**(location)


## Related Files

### Files in Same Directory

- [agent_handoff.py](./agent_handoff.py_docs.md)
- [simple_loop_no_helpers.py](./simple_loop_no_helpers.py_docs.md)
- [bare_minimum.py](./bare_minimum.py_docs.md)
- [README.md](./README.md_docs.md)
- [context_variables.py](./context_variables.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/basic/function_calling.py`

