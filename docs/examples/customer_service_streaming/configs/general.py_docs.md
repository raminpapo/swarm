# general.py

**Path:** `examples/customer_service_streaming/configs/general.py`
**Type:** PY File
**Size:** 438 bytes (0.43 KB)
**Lines:** 23

## Overview

No description available.

## File Metadata

- **Filename:** general.py
- **Extension:** .py
- **Size:** 438 bytes
- **Lines of Code:** 23
- **Path:** `examples/customer_service_streaming/configs/general.py`

## Source Code

```py
class Colors:
    HEADER = '\033[95m'
    OKBLUE = '\033[94m'
    OKCYAN = '\033[96m'
    OKGREEN = '\033[92m'
    WARNING = '\033[93m'
    RED = '\033[91m'
    ENDC = '\033[0m'
    BOLD = '\033[1m'
    UNDERLINE = '\033[4m'
    GREY = '\033[90m'

test_root = 'tests'
test_file = 'test_prompts.jsonl'
tasks_path = 'configs/swarm_tasks.json'

#Options are 'assistants' or 'local'
engine_name = 'local'

max_iterations = 5

persist = False

```


## Python Code Analysis

### Classes

- **Colors**


## Related Files

### Files in Same Directory

- [swarm_tasks.json](./swarm_tasks.json_docs.md)
- [prompts.py](./prompts.py_docs.md)
- [__init__.py](./__init__.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/general.py`

