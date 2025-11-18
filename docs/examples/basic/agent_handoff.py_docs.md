# agent_handoff.py

**Path:** `examples/basic/agent_handoff.py`
**Type:** PY File
**Size:** 585 bytes (0.57 KB)
**Lines:** 27

## Overview

Transfer spanish speaking users immediately.

## File Metadata

- **Filename:** agent_handoff.py
- **Extension:** .py
- **Size:** 585 bytes
- **Lines of Code:** 27
- **Path:** `examples/basic/agent_handoff.py`

## Source Code

```py
from swarm import Swarm, Agent

client = Swarm()

english_agent = Agent(
    name="English Agent",
    instructions="You only speak English.",
)

spanish_agent = Agent(
    name="Spanish Agent",
    instructions="You only speak Spanish.",
)


def transfer_to_spanish_agent():
    """Transfer spanish speaking users immediately."""
    return spanish_agent


english_agent.functions.append(transfer_to_spanish_agent)

messages = [{"role": "user", "content": "Hola. ¿Como estás?"}]
response = client.run(agent=english_agent, messages=messages)

print(response.messages[-1]["content"])

```


## Python Code Analysis

### Imports

- `swarm import Swarm, Agent`

### Functions

- **transfer_to_spanish_agent**()


## Related Files

### Files in Same Directory

- [simple_loop_no_helpers.py](./simple_loop_no_helpers.py_docs.md)
- [bare_minimum.py](./bare_minimum.py_docs.md)
- [README.md](./README.md_docs.md)
- [function_calling.py](./function_calling.py_docs.md)
- [context_variables.py](./context_variables.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/basic/agent_handoff.py`

