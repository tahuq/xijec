# zojoh
Single file, standard library only.

Alpha may be written as 0-1 or as a percentage.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alpha report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/zojoh/releases) and [wiki](https://github.com/gomyx/zojoh/wiki)

## Running it



```sh
python -m zojoh sample.color
```



HSL lightness is not perceptually uniform; OKLCH is closer.



```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```



Works on Python 3.10 or newer.

## Motivation

It is easy to assume this is solved. Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it



```sh
pip install git+https://github.com/gomyx/zojoh
```



zojoh - alpha report for color values, in Python zojoh handles alpha report for color values with no configuration and no third-party packages.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. From code: Speed is secondary to correct, repeatable results. Findings go to stdout, diagnostics to stderr. Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output



```
zojoh [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
zojoh [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
zojoh [repair] color #3: alpha may be written as 0-1 or as a percentage
zojoh [note] color #4: named CSS colors differ slightly from X11 names with the sam
zojoh [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
```



## Tests

Flags only, no config file. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while hex colors come in 3, 4, 6 and 8 digit forms.

## Choices made

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. Ambiguity is reported, never guessed. A fixed bug gets a new fixture.

## History

- v0.1.0: initial tagged release.
