# dituz

dituz grew out of a script I kept copying between projects to handle jsonl report in log files.

dituz: compact log utility for jsonl report (python)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones are often implied rather than written, and timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/favoq
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dituz input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
dituz: line 1: ok - time zones are often implied rather than written
dituz: line 2: warn - timestamps come in several formats in the same file once ser
dituz: line 3: ok - ANSI colour codes end up in files when a TTY is detected wro
dituz: line 4: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
dituz: line 5: ok - log rotation can split one event across two files
dituz: line 6: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
