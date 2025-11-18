# tool.py

**Path:** `examples/customer_service_streaming/src/swarm/tool.py`
**Type:** PY File
**Size:** 642 bytes (0.63 KB)
**Lines:** 27

## Overview

No description available.

## File Metadata

- **Filename:** tool.py
- **Extension:** .py
- **Size:** 642 bytes
- **Lines of Code:** 27
- **Path:** `examples/customer_service_streaming/src/swarm/tool.py`

## Source Code

```py
from pydantic import BaseModel, Field
from typing import Dict, List, Optional, Literal


class Parameter(BaseModel):
    type: str
    description: Optional[str] = None
    enum: Optional[List[str]] = Field(None, alias='choices')


class FunctionParameters(BaseModel):
    type: Literal['object']  # Ensuring it's always 'object'
    properties: Dict[str, Parameter] = {}
    required: Optional[List[str]] = None


class FunctionTool(BaseModel):
    name: str
    description: Optional[str]
    parameters: FunctionParameters


class Tool(BaseModel):
    type: str
    function: Optional[FunctionTool]
    human_input: Optional[bool] = False

```


## Python Code Analysis

### Imports

- `pydantic import BaseModel, Field`
- `typing import Dict, List, Optional, Literal`

### Classes

- **Parameter** (inherits from: BaseModel)
- **FunctionParameters** (inherits from: BaseModel)
- **FunctionTool** (inherits from: BaseModel)
- **Tool** (inherits from: BaseModel)


## Related Files

### Files in Same Directory

- [assistants.py](./assistants.py_docs.md)
- [conversation.py](./conversation.py_docs.md)
- [swarm.py](./swarm.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/src/swarm/tool.py`

