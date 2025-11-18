# test_prompts.jsonl

**Path:** `examples/customer_service_streaming/tests/test_prompts.jsonl`
**Type:** JSONL File
**Size:** 603 bytes (0.59 KB)
**Lines:** 5

## Overview

No description available.

## File Metadata

- **Filename:** test_prompts.jsonl
- **Extension:** .jsonl
- **Size:** 603 bytes
- **Lines of Code:** 5
- **Path:** `examples/customer_service_streaming/tests/test_prompts.jsonl`

## Source Code

```jsonl
{"text": "Explain the DALL-E editor interface?", "expected_assistant": "user_interface"}
{"text": "How does the OpenAI moderation API work?", "expected_assistant": "user_interface"}
{"text": "How many slices of pizza would everyone get if you split 12 slices equally among 3 people","groundtruth": "4", "expected_assistant": "user_interface"}
{"text": "Are users allowed to change DALL-E email from what they signed up with?", "expected_plan":[{"tool": "query_docs", "args": {"query": "Are users allowed to change DALL-E email from what they signed up with?"}}], "expected_assistant": "user_interface"}

```


## Related Files


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/tests/test_prompts.jsonl`

