# README.md

**Path:** `examples/triage_agent/README.md`
**Type:** MD File
**Size:** 742 bytes (0.72 KB)
**Lines:** 30

## Overview

Triage agent

## File Metadata

- **Filename:** README.md
- **Extension:** .md
- **Size:** 742 bytes
- **Lines of Code:** 30
- **Path:** `examples/triage_agent/README.md`

## Source Code

```md
# Triage agent

This example is a Swarm containing a triage agent, which takes in user inputs and chooses whether to respond directly, or triage the request
to a sales or refunds agent.

## Setup

To run the triage agent Swarm:

1. Run

```shell
python3 run.py
```

## Evals

> [!NOTE]
> These evals are intended to be examples to demonstrate functionality, but will have to be updated and catered to your particular use case.

This example uses `Pytest` to run eval unit tests. We have two tests in the `evals.py` file, one which
tests if we call the correct triage function when expected, and one which assesses if a conversation
is 'successful', as defined in our prompt in `evals.py`.

To run the evals, run

```shell
pytest evals.py
```

```


## Document Structure

### Headers

- Triage agent
  - Setup
  - Evals


## Related Files

### Files in Same Directory

- [evals_util.py](./evals_util.py_docs.md)
- [evals.py](./evals.py_docs.md)
- [agents.py](./agents.py_docs.md)
- [run.py](./run.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/triage_agent/README.md`

