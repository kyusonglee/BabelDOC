# CLAUDE.md

## Project Overview

BabelDOC is a PDF scientific paper translation and bilingual comparison library. It translates PDF documents while preserving the original layout and formatting, producing bilingual (side-by-side) or monolingual PDF output. Licensed under AGPL-3.0.

- **Version**: 0.5.23
- **Python**: >=3.10, <3.14
- **Package manager**: uv
- **Build backend**: hatchling

## Repository Structure

```
babeldoc/                          # Main package
├── main.py                        # CLI entry point (babeldoc command)
├── const.py                       # Constants, process pool, caching
├── glossary.py                    # Glossary/term management
├── progress_monitor.py            # Multi-stage progress tracking
├── format/pdf/                    # PDF processing pipeline
│   ├── high_level.py              # Main translation API (do_translate_async_stream)
│   ├── converter.py               # PDF to IL conversion
│   ├── translation_config.py      # Configuration classes (TranslationConfig)
│   ├── pdfinterp.py               # PDF interpretation
│   ├── split_manager.py           # Document splitting strategy
│   ├── result_merger.py           # Merge split document parts
│   └── document_il/               # Intermediate Language representation
│       ├── il_version_1.py        # IL data model (AUTO-GENERATED - do not edit)
│       ├── il_version_1.rnc       # IL schema source (edit this for IL changes)
│       ├── il_version_1.rng       # AUTO-GENERATED from .rnc
│       ├── il_version_1.xsd       # AUTO-GENERATED from .rnc
│       ├── frontend/              # PDF -> IL (il_creater.py)
│       ├── midend/                # Processing pipeline stages
│       │   ├── layout_parser.py
│       │   ├── paragraph_finder.py
│       │   ├── il_translator.py
│       │   ├── il_translator_llm_only.py
│       │   ├── styles_and_formulas.py
│       │   ├── table_parser.py
│       │   ├── detect_scanned_file.py
│       │   ├── automatic_term_extractor.py
│       │   └── typesetting.py
│       ├── backend/               # IL -> PDF (pdf_creater.py)
│       └── utils/                 # Helpers (fontmap, layout, paragraph, style)
├── translator/                    # Translation engine
│   ├── translator.py              # BaseTranslator, OpenAITranslator, RateLimiter
│   └── cache.py                   # SQLite translation cache (peewee ORM)
├── docvision/                     # Document layout analysis (DocLayout YOLO, RPC)
├── pdfminer/                      # Vendored/forked pdfminer.six (relaxed lint rules)
├── assets/                        # Font/model download, caching, offline packages
├── utils/                         # memory profiling, thread pool, atomic integer
└── babeldoc_exception/            # Custom exception classes
tests/                             # pytest test suite
examples/                          # Test PDFs and example IL XML files
docs/                              # MkDocs Material documentation
```

## Architecture

BabelDOC uses a three-stage **Frontend -> Midend -> Backend** pipeline:

1. **Frontend** (`document_il/frontend/`): Parses PDF into an Intermediate Language (IL)
2. **Midend** (`document_il/midend/`): Processes IL through sequential stages:
   DetectScannedFile -> LayoutParser -> TableParser -> ParagraphFinder -> StylesAndFormulas -> AutomaticTermExtractor -> ILTranslator -> Typesetting -> FontMapper
3. **Backend** (`document_il/backend/`): Generates the output PDF from processed IL

## Common Commands

```bash
# Install dependencies
uv sync

# Run CLI
uv run babeldoc --help

# Warm up asset cache (downloads fonts and models)
uv run babeldoc --warmup

# Run tests
uv run pytest

# Lint (check only)
uv run ruff check babeldoc/

# Lint with auto-fix
uv run ruff check --fix babeldoc/

# Format
uv run ruff format babeldoc/

# Translate a PDF (example)
uv run babeldoc --openai --files input.pdf --openai-api-key KEY --openai-model MODEL
```

## Code Style and Conventions

### Linting and Formatting

- **Ruff** is used for both linting and formatting
- Pre-commit hooks run ruff automatically
- CI runs Ruff and AutoCorrect on every push
- Line length: 88 characters (ruff/black compatible)
- Imports: force single-line, grouped (stdlib / third-party / local)

### Naming

- Classes: `PascalCase`
- Functions/variables: `snake_case`
- Constants: `UPPER_SNAKE_CASE`
- Private: leading underscore `_internal_state`

### Key Rules

- **Use `log.debug()` for logging. Never use `print()`.**
- Comments must be in English
- Use f-strings for string formatting
- Use type hints for function arguments and return values
- Google-style docstrings with double quotes
- Use `pathlib` over `os.path` (enforced by ruff PTH rules)
- Use absolute imports over relative imports
- Prefer 4-space indentation (no tabs)
- Conventional Commits for commit messages: `feat(translator): add openai`

### Files You Must Not Edit Manually

These are auto-generated from `il_version_1.rnc` using `trang` and `xsdata`:
- `babeldoc/format/pdf/document_il/il_version_1.py`
- `babeldoc/format/pdf/document_il/il_version_1.rng`
- `babeldoc/format/pdf/document_il/il_version_1.xsd`

To modify the IL, edit `il_version_1.rnc` and regenerate:
```bash
trang babeldoc/format/pdf/document_il/il_version_1.rnc babeldoc/format/pdf/document_il/il_version_1.rng
trang babeldoc/format/pdf/document_il/il_version_1.rnc babeldoc/format/pdf/document_il/il_version_1.xsd
xsdata generate babeldoc/format/pdf/document_il/il_version_1.xsd --package babeldoc.format.pdf.document_il
```

### Vendored pdfminer

The `babeldoc/pdfminer/` directory is a vendored fork of pdfminer.six. Most lint rules are relaxed for this directory (see `pyproject.toml` per-file-ignores). Avoid unnecessary changes here.

## Testing

- Framework: pytest
- Test directory: `tests/`
- CI matrix: Python 3.10, 3.11, 3.12, 3.13 on ubuntu-latest
- CI also runs a full translation test using OpenAI API and tests offline asset packaging

## Dependencies

- Add new dependencies via `uv add <package>` and update `pyproject.toml`
- Lock file: `uv.lock`
- Optional dependency groups: `directml`, `cuda`, `memray`

## Version Management

- Uses `bumpver` with pattern `MAJOR.MINOR.PATCH[.PYTAGNUM]`
- Version synced across: `pyproject.toml`, `babeldoc/__init__.py`, `babeldoc/main.py`, `babeldoc/const.py`

## CI/CD

| Workflow | Trigger | Purpose |
|---|---|---|
| `test.yml` | push, PR to main | Tests across Python 3.10-3.13 |
| `lint.yml` | push | Ruff linting + AutoCorrect |
| `codeql.yml` | scheduled | Security analysis |
| `docs.yml` | push | MkDocs deployment |
| `pr-lint.yml` | PR | PR title/format checks |
| `publish-to-pypi.yml` | release | Publish to PyPI |

## PR Guidelines

- PRs must be in English (issues can be Chinese or English)
- Only small PRs are accepted; discuss large changes via Issues first
- PRs modifying prompts are not accepted
- Ensure all CI checks pass before submitting
- Provide detailed descriptions of changes
