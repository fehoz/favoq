# xihup

This repository holds xihup, a dependency-free TypeScript helper that makes frontmatter guard on Markdown files predictable.

xihup: compact md utility for frontmatter guard (typescript)


## Links

- [Releases](https://github.com/fehoz/favoq/releases) and [wiki](https://github.com/fehoz/favoq/wiki)

## Why

The tool exists because CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. A related trap is that HTML blocks inside Markdown switch the parser into a different mode.

## Usage

```sh
npx xihup input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/favoq
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
xihup: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
xihup: file 2: ok - HTML blocks inside Markdown switch the parser into a differe
xihup: file 3: fix - fenced code blocks can use backticks or tildes, and the fenc
xihup: file 4: warn - heading anchors differ between renderers when titles contain
xihup: file 5: fix - trailing double spaces create hard line breaks that editors 
xihup: file 6: ok - setext headings (underlined with === or ---) are easy to mis
xihup: file 7: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
xihup: file 8: fix - HTML blocks inside Markdown switch the parser into a differe
xihup: file 9: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
