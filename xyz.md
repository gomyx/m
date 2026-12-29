# jikoc

jikoc: point it at your Dockerfiles, get a list of arg summary findings, nothing more.

jikoc - arg summary for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/m/releases) and [wiki](https://github.com/gomyx/m/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/m
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jikoc sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
jikoc [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
jikoc [repair] instruction #2: build arguments declared before FROM are only visible to FRO
jikoc [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
jikoc [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
jikoc [repair] instruction #5: a .dockerignore file controls what reaches the build context
jikoc [pass] instruction #6: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jikoc only handles arg summary for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
