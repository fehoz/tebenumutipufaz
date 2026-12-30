# huqis

This repository holds huqis, a dependency-free TypeScript helper that makes blake diff on checksums and digests predictable.

huqis: compact hash utility for blake diff (typescript)


## Links

- [Releases](https://github.com/fehoz/tebenumutipufaz/releases) and [wiki](https://github.com/fehoz/tebenumutipufaz/wiki)

## Install

```sh
npm install github:fehoz/tebenumutipufaz
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx huqis input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ.

## Example report

```
huqis: digest 1: warn - line-ending conversion changes the hash of a text file
huqis: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
huqis: digest 3: fix - hex digests may be upper or lower case for the same value
huqis: digest 4: warn - truncated digests are common in UIs but weaker
huqis: digest 5: ok - base64 and base64url encodings differ in two characters and 
huqis: digest 6: warn - the same file hashed in text mode on Windows can differ
huqis: digest 7: fix - line-ending conversion changes the hash of a text file
huqis: digest 8: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
