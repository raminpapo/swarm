# assistant.json

**Path:** `examples/customer_service_streaming/configs/assistants/user_interface/assistant.json`
**Type:** JSON File
**Size:** 400 bytes (0.39 KB)
**Lines:** 12

## Overview

No description available.

## File Metadata

- **Filename:** assistant.json
- **Extension:** .json
- **Size:** 400 bytes
- **Lines of Code:** 12
- **Path:** `examples/customer_service_streaming/configs/assistants/user_interface/assistant.json`

## Source Code

```json
[
    {
        "model": "gpt-4-0125-preview",
        "description": "You are a user interface assistant that handles all interactions with the user. Call this assistant for general questions and when no other assistant is correct for the user query.",
        "log_flag": false,
        "tools":["query_docs",
        "submit_ticket",
        "send_email"],
        "planner": "sequential"
    }
]

```


## JSON Structure

**Type:** list

**Array Length:** 1
**First Element Type:** dict

## Related Files


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/assistants/user_interface/assistant.json`

