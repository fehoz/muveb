# muveb

muveb grew out of a script I kept copying between projects to handle rename audit in Git repositories.

muveb: compact git utility for rename audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rename audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/muveb/releases) and [wiki](https://github.com/fehoz/muveb/wiki)

## Why

The tool exists because default branch names vary between main, master and others. A related trap is that shallow clones hide history that age checks depend on.

## Usage

```sh
python -m muveb input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Merged branches are not always deleted on the remote.
- Branch names can contain slashes, which look like paths.

## Install

```sh
pip install git+https://github.com/fehoz/muveb
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N refs |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on. Tags can be lightweight or annotated, with different metadata. Merged branches are not always deleted on the remote. Branch names can contain slashes, which look like paths. Commit dates and author dates differ after a rebase.

## Example report

```
muveb: ref 1: ok - default branch names vary between main, master and others
muveb: ref 2: fix - shallow clones hide history that age checks depend on
muveb: ref 3: fix - tags can be lightweight or annotated, with different metadat
muveb: ref 4: fix - merged branches are not always deleted on the remote
muveb: ref 5: ok - branch names can contain slashes, which look like paths
muveb: ref 6: ok - commit dates and author dates differ after a rebase
muveb: ref 7: fix - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
