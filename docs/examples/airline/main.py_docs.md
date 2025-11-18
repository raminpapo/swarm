# main.py

**Path:** `examples/airline/main.py`
**Type:** PY File
**Size:** 699 bytes (0.68 KB)
**Lines:** 20

## Overview

Here is what you know about the customer's details:
1. CUSTOMER_ID: customer_12345
2. NAME: John Doe
3. PHONE_NUMBER: (123) 456-7890
4. EMAIL: johndoe@example.com
5. STATUS: Premium
6. ACCOUNT_STATUS: Active
7. BALANCE: $0.00
8. LOCATION: 1234 Main St, San Francisco, CA 94123, USA

## File Metadata

- **Filename:** main.py
- **Extension:** .py
- **Size:** 699 bytes
- **Lines of Code:** 20
- **Path:** `examples/airline/main.py`

## Source Code

```py
from configs.agents import *
from swarm.repl import run_demo_loop

context_variables = {
    "customer_context": """Here is what you know about the customer's details:
1. CUSTOMER_ID: customer_12345
2. NAME: John Doe
3. PHONE_NUMBER: (123) 456-7890
4. EMAIL: johndoe@example.com
5. STATUS: Premium
6. ACCOUNT_STATUS: Active
7. BALANCE: $0.00
8. LOCATION: 1234 Main St, San Francisco, CA 94123, USA
""",
    "flight_context": """The customer has an upcoming flight from LGA (Laguardia) in NYC to LAX in Los Angeles.
The flight # is 1919. The flight departure date is 3pm ET, 5/21/2024.""",
}
if __name__ == "__main__":
    run_demo_loop(triage_agent, context_variables=context_variables, debug=True)

```


## Python Code Analysis

### Imports

- `configs.agents import *`
- `swarm.repl import run_demo_loop`


## Related Files

### Files in Same Directory

- [README.md](./README.md_docs.md)
- [__init__.py](./__init__.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/airline/main.py`

