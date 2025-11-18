# swarm.py

**Path:** `examples/customer_service_streaming/src/swarm/swarm.py`
**Type:** PY File
**Size:** 1,858 bytes (1.81 KB)
**Lines:** 47

## Overview

Processes all tasks in the order they are listed in self.tasks.

## File Metadata

- **Filename:** swarm.py
- **Extension:** .py
- **Size:** 1,858 bytes
- **Lines of Code:** 47
- **Path:** `examples/customer_service_streaming/src/swarm/swarm.py`

## Source Code

```py
import json
from openai import OpenAI
from src.tasks.task import Task, EvaluationTask
from src.swarm.engines.assistants_engine import AssistantsEngine
from src.swarm.engines.local_engine import LocalEngine
from configs.general import Colors, tasks_path

# This class represents the main control unit for deploying and managing tasks within the swarm system.


class Swarm:
    def __init__(self, engine_name, tasks=[], persist=False):
        self.tasks = tasks
        self.engine_name = engine_name
        self.engine = None
        self.persist = persist

    def deploy(self, test_mode=False, test_file_paths=None):
        """
        Processes all tasks in the order they are listed in self.tasks.
        """
        client = OpenAI()
        # Initialize swarm first
        if self.engine_name == 'assistants':
            print(f"{Colors.GREY}Selected engine: Assistants{Colors.ENDC}")
            self.engine = AssistantsEngine(client, self.tasks)
            self.engine.deploy(client, test_mode, test_file_paths)

        elif self.engine_name == 'local':
            print(f"{Colors.GREY}Selected engine: Local{Colors.ENDC}")
            self.engine = LocalEngine(client, self.tasks, persist=self.persist)
            self.engine.deploy(client, test_mode, test_file_paths)

    def load_tasks(self):
        self.tasks = []
        with open(tasks_path, 'r') as file:
            tasks_data = json.load(file)
            for task_json in tasks_data:
                task = Task(description=task_json['description'],
                            iterate=task_json.get('iterate', False),
                            evaluate=task_json.get('evaluate', False),
                            assistant=task_json.get('assistant', 'user_interface'))
                self.tasks.append(task)

    def add_task(self, task):
        self.tasks.append(task)

```


## Python Code Analysis

### Imports

- `json`
- `openai import OpenAI`
- `src.tasks.task import Task, EvaluationTask`
- `src.swarm.engines.assistants_engine import AssistantsEngine`
- `src.swarm.engines.local_engine import LocalEngine`
- `configs.general import Colors, tasks_path`

### Classes

- **Swarm**

### Functions

- **__init__**(self, engine_name, tasks=[], persist=False)
- **deploy**(self, test_mode=False, test_file_paths=None)
- **load_tasks**(self)
- **add_task**(self, task)


## Related Files

### Files in Same Directory

- [tool.py](./tool.py_docs.md)
- [assistants.py](./assistants.py_docs.md)
- [conversation.py](./conversation.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/src/swarm/swarm.py`

