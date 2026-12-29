# cedom

I wrote cedom after the third time temp stats in measured quantities broke a release; it is one TypeScript file.

cedom - temp stats for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Getting it

```sh
npm install github:gomyx/m
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cedom sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, US customary and imperial gallons differ by about 20 percent.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
cedom [pass] quantity #1: dimensionless ratios still need a stated base to compare
cedom [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
cedom [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
cedom [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
cedom [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
cedom [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cedom only handles temp stats for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
