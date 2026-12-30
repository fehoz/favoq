# hakel

This repository holds hakel, a dependency-free TypeScript helper that makes sha256 guard on checksums and digests predictable.

hakel: compact hash utility for sha256 guard (typescript)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that line-ending conversion changes the hash of a text file.

## Usage

```sh
npx hakel input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/favoq
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker.

## Example report

```
hakel: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
hakel: digest 2: ok - line-ending conversion changes the hash of a text file
hakel: digest 3: warn - the same file hashed in text mode on Windows can differ
hakel: digest 4: warn - hex digests may be upper or lower case for the same value
hakel: digest 5: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

hakel only handles sha256 guard for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
