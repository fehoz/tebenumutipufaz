# nuqas

nuqas checks network identifiers for mac diff problems and prints a short, stable report you can diff in CI.

nuqas: compact net utility for mac diff (python)


## Links

- [Releases](https://github.com/fehoz/tebenumutipufaz/releases) and [wiki](https://github.com/fehoz/tebenumutipufaz/wiki)

## Usage

```sh
python -m nuqas input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because leading zeros in dotted IPv4 are octal to some libraries. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/tebenumutipufaz
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
nuqas: record 1: fix - leading zeros in dotted IPv4 are octal to some libraries
nuqas: record 2: warn - private and reserved ranges change slowly but do change (RFC
nuqas: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
nuqas: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
nuqas: record 5: warn - IPv6 addresses have several valid textual forms for the same
nuqas: record 6: fix - CIDR blocks with host bits set are accepted by some tools an
nuqas: record 7: ok - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
