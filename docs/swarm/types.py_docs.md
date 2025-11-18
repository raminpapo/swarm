# types.py

**Path:** `swarm/types.py`
**Type:** PY File
**Size:** 1,102 bytes (1.08 KB)
**Lines:** 42

## Overview

Encapsulates the possible return values for an agent function.

    Attributes:
        value (str): The result value as a string.
        agent (Agent): The agent instance, if applicable.
        context_variables (dict): A dictionary of context variables.

## File Metadata

- **Filename:** types.py
- **Extension:** .py
- **Size:** 1,102 bytes
- **Lines of Code:** 42
- **Path:** `swarm/types.py`

## Source Code

```py
from openai.types.chat import ChatCompletionMessage
from openai.types.chat.chat_completion_message_tool_call import (
    ChatCompletionMessageToolCall,
    Function,
)
from typing import List, Callable, Union, Optional

# Third-party imports
from pydantic import BaseModel

AgentFunction = Callable[[], Union[str, "Agent", dict]]


class Agent(BaseModel):
    name: str = "Agent"
    model: str = "gpt-4o"
    instructions: Union[str, Callable[[], str]] = "You are a helpful agent."
    functions: List[AgentFunction] = []
    tool_choice: str = None
    parallel_tool_calls: bool = True


class Response(BaseModel):
    messages: List = []
    agent: Optional[Agent] = None
    context_variables: dict = {}


class Result(BaseModel):
    """
    Encapsulates the possible return values for an agent function.

    Attributes:
        value (str): The result value as a string.
        agent (Agent): The agent instance, if applicable.
        context_variables (dict): A dictionary of context variables.
    """

    value: str = ""
    agent: Optional[Agent] = None
    context_variables: dict = {}

```


## Python Code Analysis

### Imports

- `openai.types.chat import ChatCompletionMessage`
- `openai.types.chat.chat_completion_message_tool_call import (`
- `typing import List, Callable, Union, Optional`
- `pydantic import BaseModel`

### Classes

- **Agent** (inherits from: BaseModel)
- **Response** (inherits from: BaseModel)
- **Result** (inherits from: BaseModel)


## Related Files

### Files in Same Directory

- [util.py](./util.py_docs.md)
- [__init__.py](./__init__.py_docs.md)
- [core.py](./core.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `swarm/types.py`

