# swarm_tasks.json

**Path:** `examples/customer_service_streaming/configs/swarm_tasks.json`
**Type:** JSON File
**Size:** 390 bytes (0.38 KB)
**Lines:** 15

## Overview

No description available.

## File Metadata

- **Filename:** swarm_tasks.json
- **Extension:** .json
- **Size:** 390 bytes
- **Lines of Code:** 15
- **Path:** `examples/customer_service_streaming/configs/swarm_tasks.json`

## Source Code

```json
[
  {
    "description": "What is the square root of 16?"
  },
  {
    "description": "Is phone verification required for new OpenAI account creation or ChatGPT usage",
    "evaluate": true
  },
  {
    "description": "How many free tokens do I get when I sign up for an OpenAI account? Send an email to me@gmail.com containing that answer",
    "iterate": true,
    "evaluate": true
  }
]

```


## JSON Structure

**Type:** list

**Array Length:** 3
**First Element Type:** dict

## Related Files

### Files in Same Directory

- [general.py](./general.py_docs.md)
- [prompts.py](./prompts.py_docs.md)
- [__init__.py](./__init__.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/swarm_tasks.json`

