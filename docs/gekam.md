# gekam

gekam is a linter that detects commits whose author date is far in the future or before the repository started.

## Why
A wrong system clock can stamp commits years ahead. Changelog tools and blame views then order history wrongly. The check flags dates outside a sensible window.

## Install
```sh
go install codeberg.org/gekam/gekam@latest
```

## Usage
```sh
gekam --range origin/main..HEAD
gekam --skew 24h
```
```go
findings, err := gekam.OddDates("origin/main..HEAD")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
gekam returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `gekam --range origin/main..HEAD` reports:
```
commit 7d3e1f0: author date 2031-04-02 is 4 years in the future
```

## Options
| Flag | What it does |
|---|---|
| `--skew DURATION` | allowed distance from now into the future |
| `--range REVS` | commits to check |
| `--json` | output findings as JSON |

## In CI
gekam needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run gekam as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: gekam
      name: gekam
      entry: gekam --range origin/main..HEAD
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.gekam.toml` file at the repository root, which gekam reads before parsing flags.
```toml
skew = "24h"
range = "origin/main..HEAD"
json = true
```

## Limits
Imported history from other systems may have odd dates on purpose. Use --range to skip it.
