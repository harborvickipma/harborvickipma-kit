# harborvickipma-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m harborvickipma_kit.cli --help
```

```python
from harborvickipma_kit.core import HarborvickipmaTool

tool = HarborvickipmaTool()
print(tool)
```

## Layout

```
harborvickipma_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 harborvickipma
