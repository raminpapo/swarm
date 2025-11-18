# setup.cfg

**Path:** `setup.cfg`
**Type:** CFG File
**Size:** 549 bytes (0.54 KB)
**Lines:** 30

## Overview

No description available.

## File Metadata

- **Filename:** setup.cfg
- **Extension:** .cfg
- **Size:** 549 bytes
- **Lines of Code:** 30
- **Path:** `setup.cfg`

## Source Code

```cfg
[metadata]
name = swarm
version = 0.1.0
author = OpenAI Solutions
description = A lightweight, stateless multi-agent orchestration framework.
long_description = file: README.md
long_description_content_type = text/markdown
license = MIT

[options]
packages = find:
zip_safe = True
include_package_data = True
install_requires =
    numpy
    openai>=1.33.0
    pytest
    requests
    tqdm
    pre-commit
    instructor
python_requires = >=3.10

[tool.autopep8]
max_line_length = 120
ignore = E501,W6
in-place = true
recursive = true
aggressive = 3

```


## Related Files

### Files in Same Directory

- [.pre-commit-config.yaml](./.pre-commit-config.yaml_docs.md)
- [SECURITY.md](./SECURITY.md_docs.md)
- [README.md](./README.md_docs.md)
- [generate_docs.py](./generate_docs.py_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)
- [LICENSE](./LICENSE_docs.md)
- [.gitignore](./.gitignore_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `setup.cfg`

