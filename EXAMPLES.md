# qunit examples

Worked examples for qunit: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ qunit sample1.txt
qunit: locale 1: fix (fallback chain)
```

Exit status: 1.

## Example 2

```
$ qunit sample2.txt
qunit: locale 2: fix (fallback chain)
```

Exit status: 1.

## Example 3

```
$ qunit sample3.txt
qunit: locale 3: warn (fallback chain)
```

Exit status: 1.

