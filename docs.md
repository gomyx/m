# vegaq

vegaq handles sni lint for TLS certificates with no configuration and no third-party packages.

vegaq - sni lint for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m vegaq sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/gomyx/m
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
vegaq [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
vegaq [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
vegaq [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
vegaq [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
vegaq [note] certificate #5: intermediate certificates must be sent by the server; client
vegaq [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
vegaq [repair] certificate #7: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

vegaq only handles sni lint for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
