# qunit

qunit exists because locale map on locale identifiers kept going wrong in our scripts.

Locale map checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/tebenumutipufaz/releases) and [wiki](https://github.com/fehoz/tebenumutipufaz/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/tebenumutipufaz
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qunit sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |

## The problem

Plural rules vary: some languages have six plural forms. That alone justifies a check. Add the fact that fallback chains decide what a user sees when a translation is missing.

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.
- Number formatting swaps comma and period between locales.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales.

## Example run

```
[OK] qunit locale=1 plural rules vary: some languages have six plural forms
[FIXABLE] qunit locale=2 fallback chains decide what a user sees when a translation i
[WARN] qunit locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] qunit locale=4 sorting order depends on locale, not on code point order
[OK] qunit locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] qunit locale=6 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qunit only handles locale map for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
