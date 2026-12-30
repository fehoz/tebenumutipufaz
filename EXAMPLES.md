# nuqas examples

Worked examples for nuqas: each one shows a small input with a mac diff problem and the exact report it produces.

## Example 1

```
$ nuqas sample1.txt
nuqas: record 1: ok (mac diff)
```

Exit status: 0.

## Example 2

```
$ nuqas sample2.txt
nuqas: record 2: warn (mac diff)
```

Exit status: 1.

## Example 3

```
$ nuqas sample3.txt
nuqas: record 3: fix (mac diff)
```

Exit status: 1.

