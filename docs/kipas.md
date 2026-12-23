# kipas

kipas checks documentation folders for image files that no page references.

## Why
Screenshots pile up after redesigns and bloat the repository. Nobody deletes them because nobody knows which are used. The check lists every unused image.

## Install
```sh
go install github.com/kipas-dev/kipas/cmd/kipas@latest
```

## Usage
```sh
kipas docs/
kipas --pages docs/ --assets static/img
```
```go
findings, err := kipas.OrphanImages("docs")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps kipas easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `kipas docs/` meets this mistake, the report reads:
```
static/img/old-login.png (412 KB) is not referenced by any page
```

## Options
| Flag | What it does |
|---|---|
| `--pages DIR` | where to look for references |
| `--assets DIR` | where images live |
| `--json` | output findings as JSON |

## In CI
kipas needs no network access and no running services, which makes it safe for locked-down build agents. kipas is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: kipas
      name: kipas
      entry: kipas docs/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.kipas.toml` file at the repository root, which kipas reads before parsing flags.
```toml
pages = "docs/"
assets = "static/img"
json = true
```

## Limits
References built by templates or JavaScript are not seen.
