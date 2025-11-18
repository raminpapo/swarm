# task.py

**Path:** `examples/customer_service_streaming/src/tasks/task.py`
**Type:** PY File
**Size:** 750 bytes (0.73 KB)
**Lines:** 19

## Overview

No description available.

## File Metadata

- **Filename:** task.py
- **Extension:** .py
- **Size:** 750 bytes
- **Lines of Code:** 19
- **Path:** `examples/customer_service_streaming/src/tasks/task.py`

## Source Code

```py
import uuid

class Task:
    def __init__(self, description, iterate=False, evaluate=False, assistant='user_interface'):
        self.id = str(uuid.uuid4())
        self.description = description
        self.assistant = assistant
        self.iterate: bool = iterate
        self.evaluate: bool = evaluate


class EvaluationTask(Task):
    def __init__(self, description, assistant,iterate, evaluate, groundtruth, expected_assistant, eval_function, expected_plan):
        super().__init__(description=description, assistant=assistant,iterate=iterate, evaluate=evaluate)
        self.groundtruth = groundtruth
        self.expected_assistant = expected_assistant
        self.expected_plan = expected_plan
        self.eval_function = eval_function

```


## Python Code Analysis

### Imports

- `uuid`

### Classes

- **Task**
- **EvaluationTask** (inherits from: Task)

### Functions

- **__init__**(self, description, iterate=False, evaluate=False, assistant='user_interface')
- **__init__**(self, description, assistant,iterate, evaluate, groundtruth, expected_assistant, eval_function, expected_plan)


## Related Files


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/src/tasks/task.py`

