# CLAUDE.md

## What This Is

Python CLI tool that pushes local HTML/CSS/JS to CodePen via the Prefill API. Single file (`codepen_prefill.py`), zero dependencies beyond Python 3.8+.

**GitHub**: actually-useful-ai/cli-codepen

## Commands

```bash
# Run tests
python3 tests/test_codepen_prefill.py

# Inbox workflow (default batch mode)
python3 codepen_prefill.py --batch

# Batch with explicit directory
python3 codepen_prefill.py --batch ./some-dir --outfile launcher.html

# Single file to CodePen
python3 codepen_prefill.py --single index.html

# Install in dev mode
pip install -e .
```

## Architecture

Single-module CLI (`codepen_prefill.py`) with no external dependencies.

**Input modes**: `--single` (parse one HTML), `--folder` (scan directory), `--html/--css/--js` (separate files), `--batch` (launcher page for many files)

**Inbox/sent workflow**: `--batch` with no directory defaults to `inbox/`, processes HTML files, moves them to `sent/<timestamp>/`. An explicit directory resolving to `inbox/` also activates moving. `--no-move` skips the move. `--dry-run` prints launcher HTML without writes, moves, or a browser and requires an existing input directory.

**Key functions**:
- `parse_single_html()`: splits styles, scripts, externals, head, and classes into CodePen fields; inline styles and scripts retain head-to-body order, with extraction limits described in the README
- `generate_batch_html()`: launcher page with one CodePen button per file
- `ensure_dirs()` / `move_to_sent()`: inbox/sent file management
- `build_payload()`: assembles CodePen API JSON

**Command entry points**: `codepen-prefill` is a thin wrapper around `codepen_prefill.main`; package installation provides the same entry point.

## File Layout

```
codepen_prefill.py     # Main module (canonical)
codepen-prefill        # CLI wrapper
pyproject.toml         # Package config
inbox/                 # Drop HTML files here for --batch
sent/                  # Processed files moved here (timestamped subdirs)
tests/                 # Test suite (21 tests)
  test_codepen_prefill.py
  fixtures/            # Test fixtures (folder/, separate/, single/)
```

## Conventions

- Tests use plain assert + custom runner (no pytest required, but pytest-compatible)
- No external dependencies; stdlib only
- `inbox/*` and `sent/*` are gitignored (only `.gitkeep` tracked)
