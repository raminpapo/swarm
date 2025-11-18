# agents.py

**Path:** `examples/weather_agent/agents.py`
**Type:** PY File
**Size:** 561 bytes (0.55 KB)
**Lines:** 24

## Overview

Get the current weather in a given location. Location MUST be a city.

## File Metadata

- **Filename:** agents.py
- **Extension:** .py
- **Size:** 561 bytes
- **Lines of Code:** 24
- **Path:** `examples/weather_agent/agents.py`

## Source Code

```py
import json

from swarm import Agent


def get_weather(location, time="now"):
    """Get the current weather in a given location. Location MUST be a city."""
    return json.dumps({"location": location, "temperature": "65", "time": time})


def send_email(recipient, subject, body):
    print("Sending email...")
    print(f"To: {recipient}")
    print(f"Subject: {subject}")
    print(f"Body: {body}")
    return "Sent!"


weather_agent = Agent(
    name="Weather Agent",
    instructions="You are a helpful agent.",
    functions=[get_weather, send_email],
)

```


## Python Code Analysis

### Imports

- `json`
- `swarm import Agent`

### Functions

- **get_weather**(location, time="now")
- **send_email**(recipient, subject, body)


## Related Files

### Files in Same Directory

- [evals.py](./evals.py_docs.md)
- [README.md](./README.md_docs.md)
- [run.py](./run.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/weather_agent/agents.py`

