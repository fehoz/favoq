# wimod

wimod grew out of a script I kept copying between projects to handle idx summary in SQL statements.

wimod: compact sql utility for idx summary (python)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Why

The tool exists because keywords are case-insensitive but identifiers may not be. A related trap is that NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/favoq
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wimod input.sql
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
wimod: statement 1: warn - keywords are case-insensitive but identifiers may not be
wimod: statement 2: ok - NULL comparisons need IS NULL, not =
wimod: statement 3: fix - comments can hide parts of a statement from naive splitters
wimod: statement 4: ok - string literals may contain semicolons
wimod: statement 5: fix - a trailing semicolon is optional in some clients and require
wimod: statement 6: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

wimod only handles idx summary for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
