# handler.py

**Path:** `examples/customer_service_streaming/configs/tools/submit_ticket/handler.py`
**Type:** PY File
**Size:** 191 bytes (0.19 KB)
**Lines:** 5

## Overview

No description available.

## File Metadata

- **Filename:** handler.py
- **Extension:** .py
- **Size:** 191 bytes
- **Lines of Code:** 5
- **Path:** `examples/customer_service_streaming/configs/tools/submit_ticket/handler.py`

## Source Code

```py
def submit_ticket(description):
  return {'response':f'ticket created for {description}'}
def submit_ticket_assistants(description):
  return {'response':f'ticket created for {description}'}

```


## Python Code Analysis

### Functions

- **submit_ticket**(description)
- **submit_ticket_assistants**(description)


## Related Files

### Files in Same Directory

- [tool.json](./tool.json_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/tools/submit_ticket/handler.py`

