# docker-compose.yaml

**Path:** `examples/customer_service_streaming/docker-compose.yaml`
**Type:** YAML File
**Size:** 142 bytes (0.14 KB)
**Lines:** 9

## Overview

No description available.

## File Metadata

- **Filename:** docker-compose.yaml
- **Extension:** .yaml
- **Size:** 142 bytes
- **Lines of Code:** 9
- **Path:** `examples/customer_service_streaming/docker-compose.yaml`

## Source Code

```yaml
version: '3.4'
services:
  qdrant:
    image: qdrant/qdrant:v1.3.0
    restart: on-failure
    ports:
      - "6333:6333"
      - "6334:6334"

```


## Related Files

### Files in Same Directory

- [prep_data.py](./prep_data.py_docs.md)
- [main.py](./main.py_docs.md)
- [.gitignore](./.gitignore_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/docker-compose.yaml`

