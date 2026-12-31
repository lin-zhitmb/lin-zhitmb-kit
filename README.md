# lin-zhitmb-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m lin_zhitmb_kit.cli --help
```

```python
from lin_zhitmb_kit.core import LinZhitmbTool

tool = LinZhitmbTool()
print(tool)
```

## Layout

```
lin_zhitmb_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 lin-zhitmb
