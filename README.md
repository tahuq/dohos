# dohos

dohos exists because unc diff on file paths kept going wrong in our scripts.

Unc diff checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unc diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dohos/releases) and [wiki](https://github.com/tahuq/dohos/wiki)

## Quick start

```sh
python -m dohos sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: path length limits differ between systems and APIs; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/dohos
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one.

## Example run

```
[FIXABLE] dohos path=1 path length limits differ between systems and APIs
[WARN] dohos path=2 case-insensitive file systems make Readme.md and README.md c
[OK] dohos path=3 Unicode file names may be stored in NFC or NFD depending on 
[OK] dohos path=4 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] dohos path=5 symlinks can make two different paths point to one file
[FIXABLE] dohos path=6 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
