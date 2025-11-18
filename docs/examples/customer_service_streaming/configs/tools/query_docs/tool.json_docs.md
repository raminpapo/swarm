# tool.json

**Path:** `examples/customer_service_streaming/configs/tools/query_docs/tool.json`
**Type:** JSON File
**Size:** 475 bytes (0.46 KB)
**Lines:** 20

## Overview

No description available.

## File Metadata

- **Filename:** tool.json
- **Extension:** .json
- **Size:** 475 bytes
- **Lines of Code:** 20
- **Path:** `examples/customer_service_streaming/configs/tools/query_docs/tool.json`

## Source Code

```json
{
  "type": "function",
  "function": {
    "name": "query_docs",
    "description": "Tool to get information about OpenAI products to help users. This JUST querys the data, it does not respond to user.",
    "parameters": {
      "type": "object",
      "properties": {
        "query": {
          "type": "string",
          "description": "A detailed description of what the user wants to know."
        }
      },
      "required": [
        "query"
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

**Location in Repository:** `examples/customer_service_streaming/configs/tools/query_docs/tool.json`

