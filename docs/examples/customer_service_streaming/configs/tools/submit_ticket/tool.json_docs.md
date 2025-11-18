# tool.json

**Path:** `examples/customer_service_streaming/configs/tools/submit_ticket/tool.json`
**Type:** JSON File
**Size:** 460 bytes (0.45 KB)
**Lines:** 20

## Overview

No description available.

## File Metadata

- **Filename:** tool.json
- **Extension:** .json
- **Size:** 460 bytes
- **Lines of Code:** 20
- **Path:** `examples/customer_service_streaming/configs/tools/submit_ticket/tool.json`

## Source Code

```json
{
  "type": "function",
  "function": {
    "name": "submit_ticket",
    "description": "Tool to submit a help ticket for an issue or request for the OpenAI help center.",
    "parameters": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "description": "Brief description of the technical details of the complaint."
        }
      },
      "required": [
        "description"
      ]
    }
  }
}

```


## JSON Structure

**Type:** dict

### Keys

- `type`: str
- `function`: dict

## Related Files

### Files in Same Directory

- [handler.py](./handler.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/tools/submit_ticket/tool.json`

