# joxir

joxir exists because symlink loop on file paths kept going wrong in our scripts.

Symlink loop checks for file paths (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
python -m joxir sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: path length limits differ between systems and APIs. Example two: reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/joxir
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one.

## Example run

```
[OK] joxir path=1 path length limits differ between systems and APIs
[WARN] joxir path=2 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] joxir path=3 Unicode file names may be stored in NFC or NFD depending on 
[WARN] joxir path=4 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] joxir path=5 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- No release yet.
