# README.md

**Path:** `examples/weather_agent/README.md`
**Type:** MD File
**Size:** 752 bytes (0.73 KB)
**Lines:** 29

## Overview

Weather agent

## File Metadata

- **Filename:** README.md
- **Extension:** .md
- **Size:** 752 bytes
- **Lines of Code:** 29
- **Path:** `examples/weather_agent/README.md`

## Source Code

```md
# Weather agent

This example is a weather agent demonstrating function calling with a single agent. The agent has tools to get the weather of a particular city, and send an email.

## Setup

To run the weather agent Swarm:

1. Run

```shell
python3 run.py
```

## Evals

> [!NOTE]
> These evals are intended to be examples to demonstrate functionality, but will have to be updated and catered to your particular use case.

This example uses `Pytest` to run eval unit tests. We have two tests in the `evals.py` file, one which
tests if we call the `get_weather` function when expected, and one which assesses if we properly do NOT call the
`get_weather` function when we shouldn't have a tool call.

To run the evals, run

```shell
pytest evals.py
```

```


## Document Structure

### Headers

- Weather agent
  - Setup
  - Evals


## Related Files

### Files in Same Directory

- [evals.py](./evals.py_docs.md)
- [agents.py](./agents.py_docs.md)
- [run.py](./run.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/weather_agent/README.md`

