# gonen

gonen exists because lens scan on image metadata kept going wrong in our scripts.

Lens scan checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about lens scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gonen/releases) and [wiki](https://github.com/tahuq/gonen/wiki)

## The problem

What goes wrong in practice: XMP and IPTC can hold conflicting values for the same field; and separately, resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/gonen
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gonen sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared.

## Example run

```
[OK] gonen tag=1 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] gonen tag=2 resizing tools often drop metadata silently
[OK] gonen tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] gonen tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] gonen tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] gonen tag=6 metadata can leak location and device details when images ar
[OK] gonen tag=7 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] gonen tag=8 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
