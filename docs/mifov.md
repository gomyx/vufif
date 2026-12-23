# mifov

mifov checks git repositories for file names that differ only by case.

## Why
On case-insensitive filesystems, `Readme.md` and `README.md` collide. Checkouts on macOS and Windows show one file as permanently modified. The check lists such pairs before they spread.

## Install
```sh
go install codeberg.org/mifov/mifov@latest
```

## Usage
```sh
mifov .
mifov --ref HEAD
```
```go
findings, err := mifov.CaseCollisions(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from mifov means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `mifov .` on a tree with this mistake prints a line like:
```
src/Utils.ts and src/utils.ts differ only in case; case-insensitive checkouts will break
```

## Options
| Flag | What it does |
|---|---|
| `--ref REF` | check the tree at this ref |
| `--unicode` | also flag names equal after Unicode normalisation |
| `--json` | output findings as JSON |

## In CI
mifov needs no network access and no running services, which makes it safe for locked-down build agents. Running mifov in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: mifov
  run: mifov .
```

## Configuration
Defaults can live in a `.mifov.toml` file at the repository root, which mifov reads before parsing flags.
```toml
ref = "HEAD"
unicode = true
json = true
```

## Limits
It checks names in the git tree, not the working directory. Submodules are skipped.
