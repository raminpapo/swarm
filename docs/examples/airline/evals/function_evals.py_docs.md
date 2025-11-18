# function_evals.py

**Path:** `examples/airline/evals/function_evals.py`
**Type:** PY File
**Size:** 859 bytes (0.84 KB)
**Lines:** 31

## Overview

No description available.

## File Metadata

- **Filename:** function_evals.py
- **Extension:** .py
- **Size:** 859 bytes
- **Lines of Code:** 31
- **Path:** `examples/airline/evals/function_evals.py`

## Source Code

```py
import json

from examples.airline.configs.agents import *
from examples.airline.evals.eval_utils import run_function_evals

triage_test_cases = "eval_cases/triage_cases.json"
flight_modification_cases = "eval_cases/flight_modification_cases.json"

n = 5

if __name__ == "__main__":
    # Run triage_agent evals
    with open(triage_test_cases, "r") as file:
        triage_test_cases = json.load(file)
    run_function_evals(
        triage_agent,
        triage_test_cases,
        n,
        eval_path="eval_results/triage_evals.json",
    )

    # Run flight modification evals
    with open(flight_modification_cases, "r") as file:
        flight_modification_cases = json.load(file)
    run_function_evals(
        flight_modification,
        flight_modification_cases,
        n,
        eval_path="eval_results/flight_modification_evals.json",
    )

```


## Python Code Analysis

### Imports

- `json`
- `examples.airline.configs.agents import *`
- `examples.airline.evals.eval_utils import run_function_evals`


## Related Files

### Files in Same Directory

- [eval_utils.py](./eval_utils.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/airline/evals/function_evals.py`

