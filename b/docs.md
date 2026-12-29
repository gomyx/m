# zonov

zonov handles cmyk audit for color values with no configuration and no third-party packages.

zonov - cmyk audit for color values, in Python


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Running it

```sh
python -m zonov sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/m
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
zonov [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
zonov [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
zonov [pass] color #3: alpha may be written as 0-1 or as a percentage
zonov [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
zonov [pass] color #5: named CSS colors differ slightly from X11 names with the sam
zonov [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
zonov [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
zonov [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
