# monec

monec checks SQL statements for fts diff problems and prints a short, stable report you can diff in CI.

monec: compact sql utility for fts diff (python)


## Links

- [Releases](https://github.com/fehoz/monec/releases) and [wiki](https://github.com/fehoz/monec/wiki)

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, NULL comparisons need IS NULL, not =.

## Usage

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

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/monec
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be.

## Example report

```
monec: statement 1: ok - identifier quoting differs between dialects (double quotes, 
monec: statement 2: warn - NULL comparisons need IS NULL, not =
monec: statement 3: ok - a trailing semicolon is optional in some clients and require
monec: statement 4: warn - comments can hide parts of a statement from naive splitters
monec: statement 5: ok - string literals may contain semicolons
monec: statement 6: fix - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

monec only handles fts diff for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
