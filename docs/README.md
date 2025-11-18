# Swarm Documentation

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
