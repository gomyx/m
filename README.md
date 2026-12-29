# qilur

qilur: point it at your YAML documents, get a list of multi summary findings, nothing more.

qilur - multi summary for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx qilur sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/m
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces.

## Sample output

```
qilur [repair] document #1: a document can hold several streams separated by ---
qilur [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
qilur [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
qilur [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qilur [pass] document #5: anchors and aliases can expand exponentially (the billion la
qilur [note] document #6: tabs are not allowed for indentation, only spaces
qilur [repair] document #7: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qilur only handles multi summary for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
