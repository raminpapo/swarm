# evals_util.py

**Path:** `examples/triage_agent/evals_util.py`
**Type:** PY File
**Size:** 588 bytes (0.57 KB)
**Lines:** 24

## Overview

No description available.

## File Metadata

- **Filename:** evals_util.py
- **Extension:** .py
- **Size:** 588 bytes
- **Lines of Code:** 24
- **Path:** `examples/triage_agent/evals_util.py`

## Source Code

```py
from openai import OpenAI
import instructor
from pydantic import BaseModel
from typing import Optional

__client = instructor.from_openai(OpenAI())


class BoolEvalResult(BaseModel):
    value: bool
    reason: Optional[str]


def evaluate_with_llm_bool(instruction, data) -> BoolEvalResult:
    eval_result, _ = __client.chat.completions.create_with_completion(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": instruction},
            {"role": "user", "content": data},
        ],
        response_model=BoolEvalResult,
    )
    return eval_result

```


## Python Code Analysis

### Imports

- `openai import OpenAI`
- `instructor`
- `pydantic import BaseModel`
- `typing import Optional`

### Classes

- **BoolEvalResult** (inherits from: BaseModel)

### Functions

- **evaluate_with_llm_bool**(instruction, data)


## Related Files

### Files in Same Directory

- [evals.py](./evals.py_docs.md)
- [README.md](./README.md_docs.md)
- [agents.py](./agents.py_docs.md)
- [run.py](./run.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/triage_agent/evals_util.py`

