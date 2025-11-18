# handler.py

**Path:** `examples/customer_service_streaming/configs/tools/send_email/handler.py`
**Type:** PY File
**Size:** 269 bytes (0.26 KB)
**Lines:** 6

## Overview

No description available.

## File Metadata

- **Filename:** handler.py
- **Extension:** .py
- **Size:** 269 bytes
- **Lines of Code:** 6
- **Path:** `examples/customer_service_streaming/configs/tools/send_email/handler.py`

## Source Code

```py
def send_email(email_address,message):
  response = f'email sent to: {email_address} with message: {message}'
  return {'response':response}
# def send_email_assistants(tool_id,address,message):
#   return {'response':f'email sent to {address} with message {message}'}

```


## Python Code Analysis

### Functions

- **send_email**(email_address,message)
- **send_email_assistants**(tool_id,address,message)


## Related Files

### Files in Same Directory

- [tool.json](./tool.json_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/tools/send_email/handler.py`

