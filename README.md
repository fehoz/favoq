# wulaj

wulaj is a small Python tool for ansi trace on log files: it reads input, reports what it finds, and exits with a clear status code.

wulaj: compact log utility for ansi trace (python)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Usage

```sh
python -m wulaj input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line stack traces break line-oriented tools, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/favoq
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
wulaj: line 1: warn - multi-line stack traces break line-oriented tools
wulaj: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
wulaj: line 3: fix - timestamps come in several formats in the same file once ser
wulaj: line 4: fix - time zones are often implied rather than written
wulaj: line 5: warn - log rotation can split one event across two files
wulaj: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
wulaj: line 7: warn - multi-line stack traces break line-oriented tools
wulaj: line 8: ok - ANSI colour codes end up in files when a TTY is detected wro
wulaj: line 9: fix - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
