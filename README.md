# dupan

Need analyze stats for SQL statements without pulling in a framework? dupan does that one job in plain Python.

dupan: compact sql utility for analyze stats (python)


## Links

- [Releases](https://github.com/fehoz/dupan/releases) and [wiki](https://github.com/fehoz/dupan/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/dupan
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dupan input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |

## Edge cases it handles

- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be.

## Example report

```
dupan: statement 1: fix - comments can hide parts of a statement from naive splitters
dupan: statement 2: fix - NULL comparisons need IS NULL, not =
dupan: statement 3: ok - string literals may contain semicolons
dupan: statement 4: fix - a trailing semicolon is optional in some clients and require
dupan: statement 5: ok - identifier quoting differs between dialects (double quotes, 
dupan: statement 6: fix - keywords are case-insensitive but identifiers may not be
dupan: statement 7: ok - comments can hide parts of a statement from naive splitters
dupan: statement 8: ok - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
