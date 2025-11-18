# tools.py

**Path:** `examples/airline/configs/tools.py`
**Type:** PY File
**Size:** 586 bytes (0.57 KB)
**Lines:** 29

## Overview

No description available.

## File Metadata

- **Filename:** tools.py
- **Extension:** .py
- **Size:** 586 bytes
- **Lines of Code:** 29
- **Path:** `examples/airline/configs/tools.py`

## Source Code

```py
def escalate_to_agent(reason=None):
    return f"Escalating to agent: {reason}" if reason else "Escalating to agent"


def valid_to_change_flight():
    return "Customer is eligible to change flight"


def change_flight():
    return "Flight was successfully changed!"


def initiate_refund():
    status = "Refund initiated"
    return status


def initiate_flight_credits():
    status = "Successfully initiated flight credits"
    return status


def case_resolved():
    return "Case resolved. No further questions."


def initiate_baggage_search():
    return "Baggage was found!"

```


## Python Code Analysis

### Functions

- **escalate_to_agent**(reason=None)
- **valid_to_change_flight**()
- **change_flight**()
- **initiate_refund**()
- **initiate_flight_credits**()
- **case_resolved**()
- **initiate_baggage_search**()


## Related Files

### Files in Same Directory

- [agents.py](./agents.py_docs.md)
- [__init__.py](./__init__.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/airline/configs/tools.py`

