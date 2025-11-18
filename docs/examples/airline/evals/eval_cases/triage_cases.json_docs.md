# triage_cases.json

**Path:** `examples/airline/evals/eval_cases/triage_cases.json`
**Type:** JSON File
**Size:** 653 bytes (0.64 KB)
**Lines:** 27

## Overview

No description available.

## File Metadata

- **Filename:** triage_cases.json
- **Extension:** .json
- **Size:** 653 bytes
- **Lines of Code:** 27
- **Path:** `examples/airline/evals/eval_cases/triage_cases.json`

## Source Code

```json
[
    {
        "conversation": [
            {"role": "user", "content": "My bag was not delivered!"}
        ],
        "function": "transfer_to_lost_baggage"
    },
    {
        "conversation": [
            {"role": "user", "content": "I had some turbulence on my flight"}
        ],
        "function": "None"
    },
    {
        "conversation": [
            {"role": "user", "content": "I want to cancel my flight please"}
        ],
        "function": "transfer_to_flight_modification"
    },
    {
        "conversation": [
            {"role": "user", "content": "What is the meaning of life"}
        ],
        "function": "None"
    }
]

```


## JSON Structure

**Type:** list

**Array Length:** 4
**First Element Type:** dict

## Related Files

### Files in Same Directory

- [flight_modification_cases.json](./flight_modification_cases.json_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/airline/evals/eval_cases/triage_cases.json`

