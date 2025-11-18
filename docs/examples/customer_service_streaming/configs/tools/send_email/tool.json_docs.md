# tool.json

**Path:** `examples/customer_service_streaming/configs/tools/send_email/tool.json`
**Type:** JSON File
**Size:** 628 bytes (0.61 KB)
**Lines:** 25

## Overview

No description available.

## File Metadata

- **Filename:** tool.json
- **Extension:** .json
- **Size:** 628 bytes
- **Lines of Code:** 25
- **Path:** `examples/customer_service_streaming/configs/tools/send_email/tool.json`

## Source Code

```json
{
  "type": "function",
  "function": {
    "name": "send_email",
    "description": "Tool to send an email to any email address.",
    "parameters": {
      "type": "object",
      "properties": {
        "message": {
          "type": "string",
          "description": "Message content in the email. Make sure to use double quotes for any special characters."
        },
        "email_address": {
          "type": "string",
          "description": "Email address to send email to. Example: 'me@gmail.com'"
        }
      },
      "required": [
        "email_address", "message"
      ]
    }
  },
  "human_input":true
}

```


## JSON Structure

**Type:** dict

### Keys

- `type`: str
- `function`: dict
- `human_input`: bool

## Related Files

### Files in Same Directory

- [handler.py](./handler.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/tools/send_email/tool.json`

