# flight_modification_cases.json

**Path:** `examples/airline/evals/eval_cases/flight_modification_cases.json`
**Type:** JSON File
**Size:** 519 bytes (0.51 KB)
**Lines:** 21

## Overview

No description available.

## File Metadata

- **Filename:** flight_modification_cases.json
- **Extension:** .json
- **Size:** 519 bytes
- **Lines of Code:** 21
- **Path:** `examples/airline/evals/eval_cases/flight_modification_cases.json`

## Source Code

```json
[
  {
      "conversation": [
          {"role": "user", "content": "I want to change my flight to one day earlier!"}
      ],
      "function": "transfer_to_flight_change"
  },
  {
      "conversation": [
          {"role": "user", "content": "I want to cancel my flight. I can't make it anymore due to a personal conflict"}
      ],
      "function": "transfer_to_flight_cancel"
  },
  {
      "conversation": [
          {"role": "user", "content": "I dont want this flight"}
      ],
      "function": "None"
  }
]

```


## JSON Structure

**Type:** list

**Array Length:** 3
**First Element Type:** dict

## Related Files

### Files in Same Directory

- [triage_cases.json](./triage_cases.json_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/airline/evals/eval_cases/flight_modification_cases.json`

