# Using monec

This usage guide shows how to run monec on SQL statements, from a one-off fts diff check to a step in a CI job.

```sh
python -m monec input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
