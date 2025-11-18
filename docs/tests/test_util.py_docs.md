# test_util.py

**Path:** `tests/test_util.py`
**Type:** PY File
**Size:** 1,519 bytes (1.48 KB)
**Lines:** 51

## Overview

This is a complex function with a docstring.

## File Metadata

- **Filename:** test_util.py
- **Extension:** .py
- **Size:** 1,519 bytes
- **Lines of Code:** 51
- **Path:** `tests/test_util.py`

## Source Code

```py
from swarm.util import function_to_json


def test_basic_function():
    def basic_function(arg1, arg2):
        return arg1 + arg2

    result = function_to_json(basic_function)
    assert result == {
        "type": "function",
        "function": {
            "name": "basic_function",
            "description": "",
            "parameters": {
                "type": "object",
                "properties": {
                    "arg1": {"type": "string"},
                    "arg2": {"type": "string"},
                },
                "required": ["arg1", "arg2"],
            },
        },
    }


def test_complex_function():
    def complex_function_with_types_and_descriptions(
        arg1: int, arg2: str, arg3: float = 3.14, arg4: bool = False
    ):
        """This is a complex function with a docstring."""
        pass

    result = function_to_json(complex_function_with_types_and_descriptions)
    assert result == {
        "type": "function",
        "function": {
            "name": "complex_function_with_types_and_descriptions",
            "description": "This is a complex function with a docstring.",
            "parameters": {
                "type": "object",
                "properties": {
                    "arg1": {"type": "integer"},
                    "arg2": {"type": "string"},
                    "arg3": {"type": "number"},
                    "arg4": {"type": "boolean"},
                },
                "required": ["arg1", "arg2"],
            },
        },
    }

```


## Python Code Analysis

### Imports

- `swarm.util import function_to_json`

### Functions

- **test_basic_function**()
- **basic_function**(arg1, arg2)
- **test_complex_function**()


## Related Files

### Files in Same Directory

- [mock_client.py](./mock_client.py_docs.md)
- [__init__.py](./__init__.py_docs.md)
- [test_core.py](./test_core.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `tests/test_util.py`

