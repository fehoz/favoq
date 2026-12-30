# debes

debes is a Python utility that inspects TLS certificates for serial map issues and returns a precise exit code.

debes - serial map for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/favoq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m debes sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
debes [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
debes [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
debes [note] certificate #3: public certificate lifetimes are capped and keep getting sho
debes [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
debes [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
debes [repair] certificate #6: intermediate certificates must be sent by the server; client
debes [pass] certificate #7: the subject CN is ignored by modern clients when a SAN exten
debes [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
debes [pass] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
