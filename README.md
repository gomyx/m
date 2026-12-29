# balaf

balaf: point it at your YAML documents, get a list of tab fix findings, nothing more.

balaf - tab fix for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx balaf sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/m
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces.

## Sample output

```
balaf [repair] document #1: anchors and aliases can expand exponentially (the billion la
balaf [note] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
balaf [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
balaf [note] document #4: a document can hold several streams separated by ---
balaf [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
balaf [note] document #6: tabs are not allowed for indentation, only spaces
balaf [pass] document #7: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

balaf only handles tab fix for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
