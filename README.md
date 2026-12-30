# wamiq

Use wamiq when you want tar summary on archives to fail loudly in CI instead of quietly in production.

Tar summary checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/tebenumutipufaz/releases) and [wiki](https://github.com/fehoz/tebenumutipufaz/wiki)

## Quick start

```sh
python -m wamiq sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: entries with ../ in the name can write outside the target directory (zip slip); and separately, tar stores Unix permissions and owners that zip usually does not.

## Setup

```sh
pip install git+https://github.com/fehoz/tebenumutipufaz
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).
- The central directory at the end of a zip is the authoritative index.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). The central directory at the end of a zip is the authoritative index.

## Example run

```
[OK] wamiq entry=1 entries with ../ in the name can write outside the target di
[WARN] wamiq entry=2 tar stores Unix permissions and owners that zip usually does
[OK] wamiq entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] wamiq entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] wamiq entry=5 a small archive can expand to a huge size (decompression bom
[OK] wamiq entry=6 the central directory at the end of a zip is the authoritati
[WARN] wamiq entry=7 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
