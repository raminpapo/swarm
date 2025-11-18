# context_variables.py

**Path:** `examples/basic/context_variables.py`
**Type:** PY File
**Size:** 966 bytes (0.94 KB)
**Lines:** 39

## Overview

No description available.

## File Metadata

- **Filename:** context_variables.py
- **Extension:** .py
- **Size:** 966 bytes
- **Lines of Code:** 39
- **Path:** `examples/basic/context_variables.py`

## Source Code

```py
from swarm import Swarm, Agent

client = Swarm()


def instructions(context_variables):
    name = context_variables.get("name", "User")
    return f"You are a helpful agent. Greet the user by name ({name})."


def print_account_details(context_variables: dict):
    user_id = context_variables.get("user_id", None)
    name = context_variables.get("name", None)
    print(f"Account Details: {name} {user_id}")
    return "Success"


agent = Agent(
    name="Agent",
    instructions=instructions,
    functions=[print_account_details],
)

context_variables = {"name": "James", "user_id": 123}

response = client.run(
    messages=[{"role": "user", "content": "Hi!"}],
    agent=agent,
    context_variables=context_variables,
)
print(response.messages[-1]["content"])

response = client.run(
    messages=[{"role": "user", "content": "Print my account details!"}],
    agent=agent,
    context_variables=context_variables,
)
print(response.messages[-1]["content"])

```


## Python Code Analysis

### Imports

- `swarm import Swarm, Agent`

### Functions

- **instructions**(context_variables)
- **print_account_details**(context_variables: dict)


## Related Files

### Files in Same Directory

- [agent_handoff.py](./agent_handoff.py_docs.md)
- [simple_loop_no_helpers.py](./simple_loop_no_helpers.py_docs.md)
- [bare_minimum.py](./bare_minimum.py_docs.md)
- [README.md](./README.md_docs.md)
- [function_calling.py](./function_calling.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/basic/context_variables.py`

