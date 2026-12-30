# xihup examples

Worked examples for xihup: each one shows a small input with a frontmatter guard problem and the exact report it produces.

## Example 1

```
$ xihup sample1.txt
xihup: file 1: ok (frontmatter guard)
```

Exit status: 0.

## Example 2

```
$ xihup sample2.txt
xihup: file 2: warn (frontmatter guard)
```

Exit status: 1.

## Example 3

```
$ xihup sample3.txt
xihup: file 3: warn (frontmatter guard)
```

Exit status: 1.

