# newif

This repository holds newif, a dependency-free TypeScript helper that makes lease report on cron schedules predictable.

newif: compact cron utility for lease report (typescript)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Install

```sh
npm install github:fehoz/favoq
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx newif input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, some implementations accept seconds as a sixth field and others reject it. Second, time zones must be explicit or the host clock decides.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
newif: expression 1: ok - some implementations accept seconds as a sixth field and oth
newif: expression 2: ok - time zones must be explicit or the host clock decides
newif: expression 3: ok - @reboot and other macros are not portable across schedulers
newif: expression 4: fix - quiet hours spanning midnight need wrap-around logic
newif: expression 5: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
newif: expression 6: fix - daylight-saving transitions can skip or repeat a scheduled h
newif: expression 7: warn - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
