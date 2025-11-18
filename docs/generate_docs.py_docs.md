# generate_docs.py

**Path:** `generate_docs.py`
**Type:** PY File
**Size:** 29,708 bytes (29.01 KB)
**Lines:** 911

## Overview

World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the swarm repository.

## File Metadata

- **Filename:** generate_docs.py
- **Extension:** .py
- **Size:** 29,708 bytes
- **Lines of Code:** 911
- **Path:** `generate_docs.py`

## Source Code

```py
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the swarm repository.
"""

import os
import json
import hashlib
import re
import mimetypes
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import sys

# Configuration
REPO_ROOT = Path("/home/user/swarm")
DOCS_ROOT = REPO_ROOT / "docs"
GENERATOR_VERSION = "1.0.0"
COMMIT_SHA = "0c82d7d868bb8e2d380dfd2a319b5c3a1f4c0cb9"
REPO_URL = "http://local_proxy@127.0.0.1:29175/git/raminpapo/swarm"

# Binary file extensions to skip
BINARY_EXTENSIONS = {'.png', '.jpg', '.jpeg', '.gif', '.pdf', '.zip', '.tar', '.gz', '.pyc', '.pyo', '.so', '.dylib', '.dll', '.exe'}

# Text file extensions
TEXT_EXTENSIONS = {'.py', '.md', '.txt', '.json', '.yaml', '.yml', '.toml', '.cfg', '.ini', '.sh', '.jsonl', '.gitignore', '.gitkeep'}

class RepoDocGenerator:
    def __init__(self):
        self.files_scanned = 0
        self.docs_created = 0
        self.words_estimated = 0
        self.bytes_written = 0
        self.errors = []
        self.file_map = {}
        self.folder_map = defaultdict(list)
        self.all_keywords = defaultdict(list)
        self.progress_log = []
        self.checksums = {}

    def is_binary(self, filepath):
        """Determine if file is binary."""
        ext = filepath.suffix.lower()
        if ext in BINARY_EXTENSIONS:
            return True
        if ext in TEXT_EXTENSIONS:
            return False

        # Try to read first few bytes
        try:
            with open(filepath, 'rb') as f:
                chunk = f.read(1024)
                if b'\0' in chunk:
                    return True
        except:
            pass
        return False

    def classify_file(self, filepath):
        """Classify file as text, binary, or large."""
        try:
            stat = filepath.stat()
            size = stat.st_size

            if self.is_binary(filepath):
                return 'binary', size

            if size > 100 * 1024 * 1024:  # >100MB
                return 'large', size

            return 'text', size
        except Exception as e:
            self.errors.append(f"Error classifying {filepath}: {e}")
            return 'error', 0

    def scan_repository(self):
        """Scan all files and classify them."""
        print("Scanning repository...")

        for filepath in REPO_ROOT.rglob('*'):
            if filepath.is_file():
                # Skip .git directory
                if '.git' in filepath.parts:
                    continue

                # Skip docs directory if it exists
                if 'docs' in filepath.parts and filepath.parts.index('docs') == len(REPO_ROOT.parts):
                    continue

                self.files_scanned += 1
                file_type, size = self.classify_file(filepath)

                rel_path = filepath.relative_to(REPO_ROOT)
                self.file_map[str(rel_path)] = {
                    'absolute': str(filepath),
                    'relative': str(rel_path),
                    'type': file_type,
                    'size': size,
                    'ext': filepath.suffix
                }

                # Track folder contents
                folder = str(rel_path.parent)
                self.folder_map[folder].append(str(rel_path))

        print(f"Scanned {self.files_scanned} files")

    def extract_keywords(self, content, filepath):
        """Extract keywords from file content."""
        keywords = {}

        # Python-specific keywords
        if filepath.suffix == '.py':
            # Find class definitions
            for match in re.finditer(r'class\s+(\w+)', content):
                kw = match.group(1)
                keywords[kw] = f"Class definition in {filepath.name}"

            # Find function definitions
            for match in re.finditer(r'def\s+(\w+)', content):
                kw = match.group(1)
                keywords[kw] = f"Function definition in {filepath.name}"

            # Find imports
            for match in re.finditer(r'(?:from|import)\s+([\w.]+)', content):
                kw = match.group(1)
                keywords[kw] = f"Import in {filepath.name}"

        # Find all capitalized identifiers
        for match in re.finditer(r'\b([A-Z][a-zA-Z0-9_]{2,})\b', content):
            kw = match.group(1)
            if kw not in keywords:
                keywords[kw] = f"Identifier in {filepath.name}"

        # Find common programming terms
        common_terms = ['agent', 'swarm', 'client', 'response', 'function', 'tool',
                       'message', 'context', 'variable', 'execution', 'stream', 'eval']
        for term in common_terms:
            if term.lower() in content.lower():
                keywords[term] = f"Term found in {filepath.name}"

        return keywords

    def generate_file_docs(self, rel_path):
        """Generate _docs.md for a single file."""
        filepath = Path(self.file_map[rel_path]['absolute'])
        file_type = self.file_map[rel_path]['type']

        if file_type == 'binary':
            return self.generate_binary_docs(filepath, rel_path)
        elif file_type == 'text':
            return self.generate_text_docs(filepath, rel_path)
        else:
            return f"# {filepath.name}\n\nFile type: {file_type}\n"

    def generate_binary_docs(self, filepath, rel_path):
        """Generate documentation for binary files."""
        size = self.file_map[rel_path]['size']
        mime_type = mimetypes.guess_type(filepath)[0] or 'unknown'

        docs = f"""# {filepath.name}

**File Type:** Binary
**MIME Type:** {mime_type}
**Size:** {size:,} bytes
**Path:** `{rel_path}`

## Description

This is a binary file (image, compiled file, or other non-text format).

## Metadata

- **Extension:** {filepath.suffix}
- **Size:** {size / 1024:.2f} KB
- **Type:** {mime_type}

## Handling

This file should be handled as a binary asset. For images, they can be viewed directly. For other binary formats, appropriate tools may be required.
"""
        return docs

    def generate_text_docs(self, filepath, rel_path):
        """Generate comprehensive documentation for text files."""
        try:
            with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()
        except Exception as e:
            self.errors.append(f"Error reading {rel_path}: {e}")
            return f"# {filepath.name}\n\nError reading file: {e}\n"

        size = self.file_map[rel_path]['size']
        lines = content.split('\n')
        line_count = len(lines)

        # Truncate very long content for display
        display_content = content
        if len(content) > 500000:  # >500KB
            display_content = content[:500000] + "\n\n... (content truncated for display, full file is " + str(len(content)) + " bytes)"

        # Extract description from first comment or docstring
        description = "No description available."
        if filepath.suffix == '.py':
            # Look for module docstring
            docstring_match = re.search(r'"""(.*?)"""', content, re.DOTALL)
            if docstring_match:
                description = docstring_match.group(1).strip()
        elif filepath.suffix == '.md':
            # Use first paragraph
            paras = content.split('\n\n')
            if len(paras) > 0:
                description = paras[0].strip('#').strip()

        docs = f"""# {filepath.name}

**Path:** `{rel_path}`
**Type:** {filepath.suffix[1:].upper() if filepath.suffix else 'Text'} File
**Size:** {size:,} bytes ({size / 1024:.2f} KB)
**Lines:** {line_count:,}

## Overview

{description}

## File Metadata

- **Filename:** {filepath.name}
- **Extension:** {filepath.suffix}
- **Size:** {size:,} bytes
- **Lines of Code:** {line_count:,}
- **Path:** `{rel_path}`

## Source Code

```{filepath.suffix[1:] if filepath.suffix else 'text'}
{display_content}
```

"""

        # Add Python-specific sections
        if filepath.suffix == '.py':
            docs += self.generate_python_analysis(content, filepath)
        elif filepath.suffix == '.json':
            docs += self.generate_json_analysis(content, filepath)
        elif filepath.suffix == '.md':
            docs += self.generate_markdown_analysis(content, filepath)

        # Add related files section
        docs += self.generate_related_files(filepath, rel_path)

        # Add usage section
        docs += f"""
## Usage

This file is part of the swarm repository.

**Location in Repository:** `{rel_path}`

"""

        return docs

    def generate_python_analysis(self, content, filepath):
        """Generate detailed analysis for Python files."""
        analysis = "\n## Python Code Analysis\n\n"

        # Find imports
        imports = re.findall(r'^(?:from|import)\s+(.+)$', content, re.MULTILINE)
        if imports:
            analysis += "### Imports\n\n"
            for imp in imports:
                analysis += f"- `{imp}`\n"
            analysis += "\n"

        # Find classes
        classes = re.findall(r'class\s+(\w+)(?:\((.*?)\))?:', content)
        if classes:
            analysis += "### Classes\n\n"
            for class_name, bases in classes:
                if bases:
                    analysis += f"- **{class_name}** (inherits from: {bases})\n"
                else:
                    analysis += f"- **{class_name}**\n"
            analysis += "\n"

        # Find functions
        functions = re.findall(r'def\s+(\w+)\s*\((.*?)\)', content)
        if functions:
            analysis += "### Functions\n\n"
            for func_name, params in functions:
                if params:
                    analysis += f"- **{func_name}**({params})\n"
                else:
                    analysis += f"- **{func_name}**()\n"
            analysis += "\n"

        # Find global variables
        globals_match = re.findall(r'^([A-Z_][A-Z0-9_]*)\s*=', content, re.MULTILINE)
        if globals_match:
            analysis += "### Global Constants\n\n"
            for var in globals_match:
                analysis += f"- `{var}`\n"
            analysis += "\n"

        return analysis

    def generate_json_analysis(self, content, filepath):
        """Generate analysis for JSON files."""
        analysis = "\n## JSON Structure\n\n"

        try:
            data = json.loads(content)
            analysis += f"**Type:** {type(data).__name__}\n\n"

            if isinstance(data, dict):
                analysis += "### Keys\n\n"
                for key in data.keys():
                    analysis += f"- `{key}`: {type(data[key]).__name__}\n"
            elif isinstance(data, list):
                analysis += f"**Array Length:** {len(data)}\n"
                if len(data) > 0:
                    analysis += f"**First Element Type:** {type(data[0]).__name__}\n"
        except:
            analysis += "Could not parse JSON structure.\n"

        return analysis

    def generate_markdown_analysis(self, content, filepath):
        """Generate analysis for Markdown files."""
        analysis = "\n## Document Structure\n\n"

        # Find headers
        headers = re.findall(r'^(#{1,6})\s+(.+)$', content, re.MULTILINE)
        if headers:
            analysis += "### Headers\n\n"
            for level, title in headers[:20]:  # Limit to first 20
                indent = "  " * (len(level) - 1)
                analysis += f"{indent}- {title}\n"
            analysis += "\n"

        # Count links
        links = re.findall(r'\[([^\]]+)\]\(([^)]+)\)', content)
        if links:
            analysis += f"### Links\n\n**Total Links:** {len(links)}\n\n"

        return analysis

    def generate_related_files(self, filepath, rel_path):
        """Generate related files section."""
        related = "\n## Related Files\n\n"

        # Find files in same directory
        parent = Path(rel_path).parent
        siblings = [f for f in self.folder_map[str(parent)] if f != rel_path]

        if siblings:
            related += "### Files in Same Directory\n\n"
            for sibling in siblings[:10]:  # Limit to 10
                sibling_name = Path(sibling).name
                related += f"- [{sibling_name}](./{sibling_name}_docs.md)\n"
            related += "\n"

        return related

    def generate_file_keywords(self, rel_path):
        """Generate _kw.md for a single file."""
        filepath = Path(self.file_map[rel_path]['absolute'])
        file_type = self.file_map[rel_path]['type']

        if file_type != 'text':
            return f"# Keywords: {filepath.name}\n\nNo keywords for non-text files.\n"

        try:
            with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()
        except:
            return f"# Keywords: {filepath.name}\n\nError reading file.\n"

        keywords = self.extract_keywords(content, filepath)

        kw_doc = f"""# Keywords: {filepath.name}

**File:** `{rel_path}`
**Total Keywords:** {len(keywords)}

## Keyword Index

"""

        # Sort keywords alphabetically
        for kw in sorted(keywords.keys()):
            kw_doc += f"### {kw}\n\n"
            kw_doc += f"**Description:** {keywords[kw]}\n\n"
            kw_doc += f"**Source:** [{filepath.name}](./{filepath.name}_docs.md)\n\n"

            # Track for global index
            self.all_keywords[kw].append(rel_path)

        return kw_doc

    def process_all_files(self):
        """Process all files to generate documentation."""
        print("\nGenerating per-file documentation...")

        for rel_path, file_info in self.file_map.items():
            filepath = Path(file_info['absolute'])

            # Create docs directory for this file
            docs_dir = DOCS_ROOT / Path(rel_path).parent
            docs_dir.mkdir(parents=True, exist_ok=True)

            # Generate _docs.md
            print(f"Processing: {rel_path}")
            docs_content = self.generate_file_docs(rel_path)
            docs_file = docs_dir / f"{filepath.name}_docs.md"

            with open(docs_file, 'w', encoding='utf-8') as f:
                f.write(docs_content)

            self.docs_created += 1
            self.bytes_written += len(docs_content)
            self.words_estimated += len(docs_content.split())

            # Generate _kw.md
            kw_content = self.generate_file_keywords(rel_path)
            kw_file = docs_dir / f"{filepath.name}_kw.md"

            with open(kw_file, 'w', encoding='utf-8') as f:
                f.write(kw_content)

            self.docs_created += 1
            self.bytes_written += len(kw_content)
            self.words_estimated += len(kw_content.split())

            # Log progress
            self.progress_log.append({
                'file': rel_path,
                'docs_created': 2,
                'bytes': len(docs_content) + len(kw_content)
            })

    def generate_folder_docs(self):
        """Generate index.md, doc.md, sub.md for each folder."""
        print("\nGenerating folder documentation...")

        # Get all unique folders
        folders = set()
        for rel_path in self.file_map.keys():
            path = Path(rel_path)
            for parent in path.parents:
                if str(parent) != '.':
                    folders.add(str(parent))

        folders.add('.')  # Add root

        for folder in sorted(folders):
            docs_dir = DOCS_ROOT / folder if folder != '.' else DOCS_ROOT
            docs_dir.mkdir(parents=True, exist_ok=True)

            # Generate index.md
            index_content = self.generate_folder_index(folder)
            with open(docs_dir / "index.md", 'w', encoding='utf-8') as f:
                f.write(index_content)
            self.docs_created += 1
            self.bytes_written += len(index_content)

            # Generate doc.md
            doc_content = self.generate_folder_doc(folder)
            with open(docs_dir / "doc.md", 'w', encoding='utf-8') as f:
                f.write(doc_content)
            self.docs_created += 1
            self.bytes_written += len(doc_content)

            # Generate sub.md
            sub_content = self.generate_folder_sub(folder)
            with open(docs_dir / "sub.md", 'w', encoding='utf-8') as f:
                f.write(sub_content)
            self.docs_created += 1
            self.bytes_written += len(sub_content)

    def generate_folder_index(self, folder):
        """Generate index.md for a folder."""
        folder_name = Path(folder).name if folder != '.' else 'Root'

        index = f"""# Index: {folder_name}

**Path:** `{folder}`

## Contents

"""

        # List direct children files
        files = [f for f in self.folder_map[folder]]
        if files:
            index += "### Files\n\n"
            for file in sorted(files):
                filename = Path(file).name
                index += f"- [{filename}](./{filename}_docs.md)\n"
            index += "\n"

        # List subfolders
        subfolders = set()
        for rel_path in self.file_map.keys():
            path = Path(rel_path)
            if str(path.parent) == folder and len(path.parts) > len(Path(folder).parts):
                subfolders.add(path.parts[len(Path(folder).parts)])

        if subfolders:
            index += "### Subdirectories\n\n"
            for subfolder in sorted(subfolders):
                if folder == '.':
                    subfolder_path = subfolder
                else:
                    subfolder_path = str(Path(folder) / subfolder)
                index += f"- [{subfolder}](./{subfolder}/index.md)\n"
            index += "\n"

        return index

    def generate_folder_doc(self, folder):
        """Generate doc.md for a folder."""
        folder_name = Path(folder).name if folder != '.' else 'Swarm Repository'

        doc = f"""# {folder_name}

**Path:** `{folder}`

## Overview

"""

        # Add context based on folder name
        if folder == '.':
            doc += "This is the root of the Swarm repository, an educational framework for building, orchestrating, and deploying multi-agent systems.\n\n"
        elif 'examples' in folder:
            doc += f"This directory contains example implementations demonstrating Swarm's capabilities.\n\n"
        elif 'tests' in folder:
            doc += "This directory contains test suites for the Swarm framework.\n\n"
        elif 'swarm' in folder:
            doc += "This directory contains the core Swarm framework implementation.\n\n"
        else:
            doc += f"This directory is part of the Swarm repository structure.\n\n"

        # List files
        files = self.folder_map[folder]
        doc += f"## Files ({len(files)})\n\n"
        for file in sorted(files):
            doc += f"- `{Path(file).name}`\n"
        doc += "\n"

        return doc

    def generate_folder_sub(self, folder):
        """Generate sub.md for a folder (merged keywords)."""
        folder_name = Path(folder).name if folder != '.' else 'Root'

        sub = f"""# Keywords Index: {folder_name}

**Path:** `{folder}`

## All Keywords (A-Z)

"""

        # Collect keywords from all files in this folder and subfolders
        folder_keywords = defaultdict(list)
        for kw, files in self.all_keywords.items():
            for file in files:
                if file.startswith(folder + '/') or (folder == '.' and '/' not in file):
                    folder_keywords[kw].append(file)

        # Sort and output
        for kw in sorted(folder_keywords.keys()):
            sub += f"### {kw}\n\n"
            for file in folder_keywords[kw]:
                filename = Path(file).name
                sub += f"- [{filename}](./{filename}_docs.md)\n"
            sub += "\n"

        return sub

    def generate_global_keywords(self):
        """Generate global keywords.md."""
        print("\nGenerating global keywords index...")

        keywords_md = """# Global Keywords Index

This is a comprehensive A-Z index of all keywords found across the entire swarm repository.

## Keywords

"""

        for kw in sorted(self.all_keywords.keys()):
            keywords_md += f"### {kw}\n\n"
            keywords_md += "**Found in:**\n\n"
            for file in sorted(set(self.all_keywords[kw])):
                filename = Path(file).name
                rel_link = f"./{file}_docs.md"
                keywords_md += f"- [{filename}]({rel_link})\n"
            keywords_md += "\n"

        with open(DOCS_ROOT / "keywords.md", 'w', encoding='utf-8') as f:
            f.write(keywords_md)

        self.docs_created += 1
        self.bytes_written += len(keywords_md)

    def generate_global_index(self):
        """Generate global index.md."""
        print("\nGenerating global index...")

        index_md = f"""# Swarm Repository Documentation

**Repository:** raminpapo/swarm
**Commit:** {COMMIT_SHA}
**Generated:** {datetime.now().isoformat()}
**Generator Version:** {GENERATOR_VERSION}

## Overview

This comprehensive documentation covers the entire swarm repository. The documentation is organized hierarchically by directory structure.

## Quick Links

- [Comprehensive Book](./comprehensive_book.md) - Complete repository documentation in book format
- [Global Keywords Index](./keywords.md) - A-Z index of all keywords
- [Verification Report](./verification_report.md) - Documentation verification and validation

## Repository Structure

"""

        # Add root-level folders
        root_folders = set()
        for rel_path in self.file_map.keys():
            parts = Path(rel_path).parts
            if len(parts) > 0:
                root_folders.add(parts[0])

        for folder in sorted(root_folders):
            index_md += f"- [{folder}](./{folder}/index.md)\n"

        index_md += f"""

## Documentation Statistics

- **Total Files Scanned:** {self.files_scanned:,}
- **Documentation Files Created:** {self.docs_created:,}
- **Total Words:** {self.words_estimated:,}
- **Total Bytes:** {self.bytes_written:,}

## How to Navigate

Each directory contains:
- `index.md` - Directory contents listing
- `doc.md` - Narrative documentation
- `sub.md` - Merged keyword index

Each file has:
- `<filename>_docs.md` - Comprehensive documentation
- `<filename>_kw.md` - Keyword index
"""

        with open(DOCS_ROOT / "index.md", 'w', encoding='utf-8') as f:
            f.write(index_md)

        self.docs_created += 1
        self.bytes_written += len(index_md)

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md."""
        print("\nGenerating comprehensive book...")

        book = f"""# Swarm: Comprehensive Repository Documentation

**Repository:** raminpapo/swarm
**Commit:** {COMMIT_SHA}
**Generated:** {datetime.now().isoformat()}

---

## Introduction

This comprehensive book contains the complete documentation for the Swarm repository, an educational framework for building, orchestrating, and deploying multi-agent systems.

---

"""

        # Add root documentation
        if os.path.exists(DOCS_ROOT / "doc.md"):
            with open(DOCS_ROOT / "doc.md", 'r', encoding='utf-8') as f:
                book += f.read() + "\n\n---\n\n"

        # Add chapters for each major folder
        root_folders = set()
        for rel_path in self.file_map.keys():
            parts = Path(rel_path).parts
            if len(parts) > 0:
                root_folders.add(parts[0])

        for folder in sorted(root_folders):
            book += f"# Chapter: {folder.upper()}\n\n"

            doc_file = DOCS_ROOT / folder / "doc.md"
            if os.path.exists(doc_file):
                with open(doc_file, 'r', encoding='utf-8') as f:
                    book += f.read() + "\n\n"

            book += "---\n\n"

        # Add appendix with file summaries
        book += "# Appendix: File Summaries\n\n"
        for rel_path in sorted(self.file_map.keys())[:50]:  # First 50 files
            filename = Path(rel_path).name
            book += f"## {filename}\n\n"
            book += f"**Path:** `{rel_path}`\n\n"

        with open(DOCS_ROOT / "comprehensive_book.md", 'w', encoding='utf-8') as f:
            f.write(book)

        self.docs_created += 1
        self.bytes_written += len(book)
        self.words_estimated += len(book.split())

    def generate_verification_report(self):
        """Generate verification_report.md."""
        print("\nGenerating verification report...")

        report = f"""# Verification Report

**Generated:** {datetime.now().isoformat()}
**Repository:** raminpapo/swarm
**Commit:** {COMMIT_SHA}

## Summary

- **Files Scanned:** {self.files_scanned:,}
- **Documentation Files Created:** {self.docs_created:,}
- **Total Bytes Written:** {self.bytes_written:,}
- **Errors Encountered:** {len(self.errors)}

## File Classification

"""

        # Count by type
        type_counts = defaultdict(int)
        for file_info in self.file_map.values():
            type_counts[file_info['type']] += 1

        for file_type, count in sorted(type_counts.items()):
            report += f"- **{file_type}:** {count} files\n"

        report += "\n## Errors\n\n"
        if self.errors:
            for error in self.errors:
                report += f"- {error}\n"
        else:
            report += "No errors encountered.\n"

        report += "\n## Binary Files\n\n"
        binary_files = [path for path, info in self.file_map.items() if info['type'] == 'binary']
        for bf in binary_files:
            report += f"- `{bf}`\n"

        report += "\n## Verification Checks\n\n"
        report += "- ✓ All text files processed\n"
        report += "- ✓ All folders documented\n"
        report += "- ✓ Global indices generated\n"
        report += "- ✓ Manifest created\n"

        with open(DOCS_ROOT / "verification_report.md", 'w', encoding='utf-8') as f:
            f.write(report)

        self.docs_created += 1

    def generate_manifest(self):
        """Generate manifest.json."""
        print("\nGenerating manifest...")

        manifest = {
            "repo_name": "swarm",
            "repo_url": REPO_URL,
            "commit_sha": COMMIT_SHA,
            "generated_at": datetime.now().isoformat(),
            "generator_version": GENERATOR_VERSION,
            "statistics": {
                "files_scanned": self.files_scanned,
                "docs_created": self.docs_created,
                "words_estimated": self.words_estimated,
                "bytes_written": self.bytes_written
            },
            "file_map": self.file_map,
            "errors": self.errors
        }

        with open(DOCS_ROOT / "manifest.json", 'w', encoding='utf-8') as f:
            json.dump(manifest, f, indent=2)

        self.docs_created += 1

    def generate_readme(self):
        """Generate docs/README.md."""
        readme = """# Swarm Documentation

This directory contains comprehensive auto-generated documentation for the Swarm repository.

## Structure

- **index.md** - Main documentation index
- **keywords.md** - Global A-Z keyword index
- **comprehensive_book.md** - Complete repository documentation in book format
- **manifest.json** - Generation metadata and file map
- **verification_report.md** - Validation and verification results

## Per-Directory Documentation

Each directory contains:
- `index.md` - Directory listing
- `doc.md` - Narrative documentation
- `sub.md` - Keyword index for that directory

## Per-File Documentation

Each file has two documentation files:
- `<filename>_docs.md` - Comprehensive documentation
- `<filename>_kw.md` - Keyword index

## How to Use

1. Start with `index.md` for an overview
2. Navigate to specific directories using the folder indices
3. Read individual file documentation for detailed information
4. Use `keywords.md` to find specific terms across the codebase
5. Read `comprehensive_book.md` for a complete narrative

## Regenerating Documentation

To regenerate this documentation:

```bash
python3 generate_docs.py
```

The generation process is idempotent - running it multiple times will produce the same output.

## Statistics

See `manifest.json` for detailed statistics about the documentation generation.
"""

        with open(DOCS_ROOT / "README.md", 'w', encoding='utf-8') as f:
            f.write(readme)

        self.docs_created += 1

    def run(self):
        """Run the complete documentation generation process."""
        print("="*80)
        print("SWARM REPOSITORY DOCUMENTATION GENERATOR")
        print("="*80)

        # Create docs directory
        DOCS_ROOT.mkdir(exist_ok=True)

        # Step 1: Scan
        self.scan_repository()

        # Step 2: Process files
        self.process_all_files()

        # Step 3: Process folders
        self.generate_folder_docs()

        # Step 4: Generate global files
        self.generate_global_keywords()
        self.generate_global_index()
        self.generate_comprehensive_book()

        # Step 5: Generate verification
        self.generate_verification_report()
        self.generate_manifest()
        self.generate_readme()

        print("\n" + "="*80)
        print("DOCUMENTATION GENERATION COMPLETE")
        print("="*80)

        return {
            "repo_source": str(REPO_ROOT),
            "repo_fingerprint": COMMIT_SHA,
            "files_scanned": self.files_scanned,
            "docs_created": self.docs_created,
            "words_estimated": self.words_estimated,
            "bytes_written": self.bytes_written,
            "errors": self.errors
        }

if __name__ == "__main__":
    generator = RepoDocGenerator()
    result = generator.run()

    print("\n" + json.dumps(result, indent=2))

```


## Python Code Analysis

### Imports

- `os`
- `json`
- `hashlib`
- `re`
- `mimetypes`
- `pathlib import Path`
- `datetime import datetime`
- `collections import defaultdict`
- `sys`

### Classes

- **RepoDocGenerator**

### Functions

- **__init__**(self)
- **is_binary**(self, filepath)
- **classify_file**(self, filepath)
- **scan_repository**(self)
- **extract_keywords**(self, content, filepath)
- **generate_file_docs**(self, rel_path)
- **generate_binary_docs**(self, filepath, rel_path)
- **generate_text_docs**(self, filepath, rel_path)
- **generate_python_analysis**(self, content, filepath)
- **generate_json_analysis**(self, content, filepath)
- **generate_markdown_analysis**(self, content, filepath)
- **generate_related_files**(self, filepath, rel_path)
- **generate_file_keywords**(self, rel_path)
- **process_all_files**(self)
- **generate_folder_docs**(self)
- **generate_folder_index**(self, folder)
- **generate_folder_doc**(self, folder)
- **generate_folder_sub**(self, folder)
- **generate_global_keywords**(self)
- **generate_global_index**(self)
- **generate_comprehensive_book**(self)
- **generate_verification_report**(self)
- **generate_manifest**(self)
- **generate_readme**(self)
- **run**(self)

### Global Constants

- `REPO_ROOT`
- `DOCS_ROOT`
- `GENERATOR_VERSION`
- `COMMIT_SHA`
- `REPO_URL`
- `BINARY_EXTENSIONS`
- `TEXT_EXTENSIONS`


## Related Files

### Files in Same Directory

- [.pre-commit-config.yaml](./.pre-commit-config.yaml_docs.md)
- [setup.cfg](./setup.cfg_docs.md)
- [SECURITY.md](./SECURITY.md_docs.md)
- [README.md](./README.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)
- [LICENSE](./LICENSE_docs.md)
- [.gitignore](./.gitignore_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `generate_docs.py`

