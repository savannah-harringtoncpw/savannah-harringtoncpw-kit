# savannah-harringtoncpw-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m savannah_harringtoncpw_kit.cli --help
```

```python
from savannah_harringtoncpw_kit.core import SavannahHarringtoncpwTool

tool = SavannahHarringtoncpwTool()
print(tool)
```

## Layout

```
savannah_harringtoncpw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 savannah-harringtoncpw
