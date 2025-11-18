# evals.py

**Path:** `examples/weather_agent/evals.py`
**Type:** PY File
**Size:** 1,041 bytes (1.02 KB)
**Lines:** 45

## Overview

No description available.

## File Metadata

- **Filename:** evals.py
- **Extension:** .py
- **Size:** 1,041 bytes
- **Lines of Code:** 45
- **Path:** `examples/weather_agent/evals.py`

## Source Code

```py
from swarm import Swarm
from agents import weather_agent
import pytest

client = Swarm()


def run_and_get_tool_calls(agent, query):
    message = {"role": "user", "content": query}
    response = client.run(
        agent=agent,
        messages=[message],
        execute_tools=False,
    )
    return response.messages[-1].get("tool_calls")


@pytest.mark.parametrize(
    "query",
    [
        "What's the weather in NYC?",
        "Tell me the weather in London.",
        "Do I need an umbrella today? I'm in chicago.",
    ],
)
def test_calls_weather_when_asked(query):
    tool_calls = run_and_get_tool_calls(weather_agent, query)

    assert len(tool_calls) == 1
    assert tool_calls[0]["function"]["name"] == "get_weather"


@pytest.mark.parametrize(
    "query",
    [
        "Who's the president of the United States?",
        "What is the time right now?",
        "Hi!",
    ],
)
def test_does_not_call_weather_when_not_asked(query):
    tool_calls = run_and_get_tool_calls(weather_agent, query)

    assert not tool_calls

```


## Python Code Analysis

### Imports

- `swarm import Swarm`
- `agents import weather_agent`
- `pytest`

### Functions

- **run_and_get_tool_calls**(agent, query)
- **test_calls_weather_when_asked**(query)
- **test_does_not_call_weather_when_not_asked**(query)


## Related Files

### Files in Same Directory

- [README.md](./README.md_docs.md)
- [agents.py](./agents.py_docs.md)
- [run.py](./run.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/weather_agent/evals.py`

