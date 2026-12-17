# joxir

A tiny Python checker: store summary for archives, readable in one sitting.

Store summary checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about store summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/joxir/releases) and [wiki](https://github.com/tahuq/joxir/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/joxir
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m joxir sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- Timestamps in zip have two-second resolution and no time zone.
- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[WARN] joxir entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] joxir entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] joxir entry=3 a small archive can expand to a huge size (decompression bom
[FIXABLE] joxir entry=4 timestamps in zip have two-second resolution and no time zon
[WARN] joxir entry=5 entries with ../ in the name can write outside the target di
[FIXABLE] joxir entry=6 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
