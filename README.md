# tenoj

tenoj is a small Python tool for date score on CSV files: it reads input, reports what it finds, and exits with a clear status code.

tenoj: compact csv utility for date score (python)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/favoq
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tenoj input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Mixed line endings appear when files are concatenated.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row.

## Example report

```
tenoj: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
tenoj: row 2: fix - header names often differ only in case, spaces or punctuatio
tenoj: row 3: fix - Excel adds a BOM and may use semicolons in some locales
tenoj: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
tenoj: row 5: fix - mixed line endings appear when files are concatenated
tenoj: row 6: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
