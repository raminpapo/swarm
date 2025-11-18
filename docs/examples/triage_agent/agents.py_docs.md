# agents.py

**Path:** `examples/triage_agent/agents.py`
**Type:** PY File
**Size:** 1,465 bytes (1.43 KB)
**Lines:** 47

## Overview

Refund an item. Refund an item. Make sure you have the item_id of the form item_... Ask for user confirmation before processing the refund.

## File Metadata

- **Filename:** agents.py
- **Extension:** .py
- **Size:** 1,465 bytes
- **Lines of Code:** 47
- **Path:** `examples/triage_agent/agents.py`

## Source Code

```py
from swarm import Agent


def process_refund(item_id, reason="NOT SPECIFIED"):
    """Refund an item. Refund an item. Make sure you have the item_id of the form item_... Ask for user confirmation before processing the refund."""
    print(f"[mock] Refunding item {item_id} because {reason}...")
    return "Success!"


def apply_discount():
    """Apply a discount to the user's cart."""
    print("[mock] Applying discount...")
    return "Applied discount of 11%"


triage_agent = Agent(
    name="Triage Agent",
    instructions="Determine which agent is best suited to handle the user's request, and transfer the conversation to that agent.",
)
sales_agent = Agent(
    name="Sales Agent",
    instructions="Be super enthusiastic about selling bees.",
)
refunds_agent = Agent(
    name="Refunds Agent",
    instructions="Help the user with a refund. If the reason is that it was too expensive, offer the user a refund code. If they insist, then process the refund.",
    functions=[process_refund, apply_discount],
)


def transfer_back_to_triage():
    """Call this function if a user is asking about a topic that is not handled by the current agent."""
    return triage_agent


def transfer_to_sales():
    return sales_agent


def transfer_to_refunds():
    return refunds_agent


triage_agent.functions = [transfer_to_sales, transfer_to_refunds]
sales_agent.functions.append(transfer_back_to_triage)
refunds_agent.functions.append(transfer_back_to_triage)

```


## Python Code Analysis

### Imports

- `swarm import Agent`

### Functions

- **process_refund**(item_id, reason="NOT SPECIFIED")
- **apply_discount**()
- **transfer_back_to_triage**()
- **transfer_to_sales**()
- **transfer_to_refunds**()


## Related Files

### Files in Same Directory

- [evals_util.py](./evals_util.py_docs.md)
- [evals.py](./evals.py_docs.md)
- [README.md](./README.md_docs.md)
- [run.py](./run.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/triage_agent/agents.py`

