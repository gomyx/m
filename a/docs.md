# daxap

daxap handles nan stats for TOML files with no configuration and no third-party packages.

daxap - nan stats for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/m
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m daxap sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
daxap [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
daxap [repair] table #2: dotted keys and table headers can define the same table in c
daxap [pass] table #3: integers are 64-bit, so larger values must be strings
daxap [note] table #4: a table cannot be defined twice, even with the same keys
daxap [pass] table #5: local date-times carry no offset and are easy to misread as 
daxap [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

daxap only handles nan stats for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
