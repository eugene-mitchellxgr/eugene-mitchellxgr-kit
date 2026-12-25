# eugene-mitchellxgr-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m eugene_mitchellxgr_kit.cli --help
```

```python
from eugene_mitchellxgr_kit.core import EugeneMitchellxgrTool

tool = EugeneMitchellxgrTool()
print(tool)
```

## Layout

```
eugene_mitchellxgr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 eugene-mitchellxgr
