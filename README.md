# pusoh

pusoh is a small Python tool for redirect trace on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

pusoh: compact http utility for redirect trace (python)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/favoq
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m pusoh input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, a CORS preflight is only sent for non-simple methods or headers. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code.

## Example report

```
pusoh: request 1: fix - a CORS preflight is only sent for non-simple methods or head
pusoh: request 2: ok - Vary: Origin is needed when the allowed origin depends on th
pusoh: request 3: ok - header names are case-insensitive but some proxies still man
pusoh: request 4: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
pusoh: request 5: fix - a 304 response carries no body, so validators matter
pusoh: request 6: warn - redirects drop or keep the method depending on the status co
pusoh: request 7: fix - a CORS preflight is only sent for non-simple methods or head
pusoh: request 8: ok - Vary: Origin is needed when the allowed origin depends on th
pusoh: request 9: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
