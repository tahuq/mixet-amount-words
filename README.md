# mixet-amount-words

Lint-style amount words checks for monetary amounts, implemented in Python with zero dependencies.

Amount words checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about amount words
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/mixet-amount-words/releases) and [wiki](https://github.com/tahuq/mixet-amount-words/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/mixet-amount-words
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mixet-amount-words sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: currencies have different minor units: JPY has none, KWD has three. Example two: floating-point arithmetic cannot represent most decimal cents exactly.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies.

## Example run

```
[OK] mixet-amount-words amount=1 currencies have different minor units: JPY has none, KWD has
[OK] mixet-amount-words amount=2 floating-point arithmetic cannot represent most decimal cent
[WARN] mixet-amount-words amount=3 ISO 4217 codes change when currencies are redenominated
[FIXABLE] mixet-amount-words amount=4 rounding rules (half-even vs half-up) change totals
[OK] mixet-amount-words amount=5 splitting an amount three ways must place the leftover cent 
[OK] mixet-amount-words amount=6 a symbol like $ is shared by many currencies
[FIXABLE] mixet-amount-words amount=7 currencies have different minor units: JPY has none, KWD has
[OK] mixet-amount-words amount=8 floating-point arithmetic cannot represent most decimal cent
[WARN] mixet-amount-words amount=9 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
