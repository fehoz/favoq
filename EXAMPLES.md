# hakel examples

Worked examples for hakel: each one shows a small input with a sha256 guard problem and the exact report it produces.

## Example 1

```
$ hakel sample1.txt
hakel: digest 1: ok (sha256 guard)
```

Exit status: 0.

## Example 2

```
$ hakel sample2.txt
hakel: digest 2: fix (sha256 guard)
```

Exit status: 1.

## Example 3

```
$ hakel sample3.txt
hakel: digest 3: warn (sha256 guard)
```

Exit status: 1.

