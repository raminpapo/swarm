# run.py

**Path:** `examples/customer_service_streaming/src/runs/run.py`
**Type:** PY File
**Size:** 1,471 bytes (1.44 KB)
**Lines:** 42

## Overview

No description available.

## File Metadata

- **Filename:** run.py
- **Extension:** .py
- **Size:** 1,471 bytes
- **Lines of Code:** 42
- **Path:** `examples/customer_service_streaming/src/runs/run.py`

## Source Code

```py
from configs.prompts import LOCAL_PLANNER_PROMPT
from src.utils import get_completion
import json

class Run:
    def __init__(self,assistant,request,client):
        self.assistant = assistant
        self.request = request
        self.client = client
        self.status = None
        self.response = None


    def initiate(self, planner):
        self.status = 'in_progress'
        if planner=='sequential':
            plan = self.generate_plan()
            return plan

    def generate_plan(self,task=None):
        if not task:
            task = self.request
        completion = get_completion(self.client,[{'role':'user','content':LOCAL_PLANNER_PROMPT.format(tools=self.assistant.tools,task=task)}])
        response_string = completion.content
        #Parse out just list in case
        try: # see if plan
            start_pos = response_string.find('[')
            end_pos = response_string.rfind(']')

            if start_pos != -1 and end_pos != -1 and start_pos < end_pos:
                response_truncated = response_string[start_pos:end_pos+1]
                response_formatted = json.loads(response_truncated)
                return response_formatted
            else:
                try:
                    response_formatted = json.loads(response_string)
                    return response_formatted
                except:
                    return "Response not in correct format"
        except:
            return response_string

```


## Python Code Analysis

### Imports

- `configs.prompts import LOCAL_PLANNER_PROMPT`
- `src.utils import get_completion`
- `json`

### Classes

- **Run**

### Functions

- **__init__**(self,assistant,request,client)
- **initiate**(self, planner)
- **generate_plan**(self,task=None)


## Related Files


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/src/runs/run.py`

