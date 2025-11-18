# docker-compose.yaml

**Path:** `examples/support_bot/docker-compose.yaml`
**Type:** YAML File
**Size:** 122 bytes (0.12 KB)
**Lines:** 8

## Overview

No description available.

## File Metadata

- **Filename:** docker-compose.yaml
- **Extension:** .yaml
- **Size:** 122 bytes
- **Lines of Code:** 8
- **Path:** `examples/support_bot/docker-compose.yaml`

## Source Code

```yaml
version: '3.4'
services:
  qdrant:
    image: qdrant/qdrant:v1.3.0
    restart: on-failure
    ports:
      - "6335:6335"

```


## Related Files

### Files in Same Directory

- [prep_data.py](./prep_data.py_docs.md)
- [customer_service.py](./customer_service.py_docs.md)
- [requirements.txt](./requirements.txt_docs.md)
- [README.md](./README.md_docs.md)
- [main.py](./main.py_docs.md)
- [__init__.py](./__init__.py_docs.md)
- [Makefile](./Makefile_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/support_bot/docker-compose.yaml`

