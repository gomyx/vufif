# mabed

mabed is a linter that checks Helm charts for values referenced in templates but missing from `values.yaml`.

## Why
A template that reads `.Values.ingress.tlsSecret` renders an empty string when the key is absent. The chart installs, but the resource is wrong in a subtle way. Listing undeclared values shows where defaults are missing.

## Install
```sh
go install codeberg.org/mabed/mabed@latest
```

## Usage
```sh
mabed charts/api
mabed --strict charts/
```
```go
findings, err := mabed.UndeclaredValues("charts/api")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from mabed means it detected at least one problem, so a CI step fails without extra glue. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `mabed charts/api` on a project that has the mistake:
```
templates/ingress.yaml:18  .Values.ingress.tlsSecret is not defined in values.yaml
```

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report values declared but never used |
| `--values FILE` | extra values files to treat as declared |
| `--json` | output findings as JSON |

## In CI
mabed works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, mabed gives the same answer on a laptop and on a build server.
```yaml
- name: mabed
  run: mabed charts/api
```

## Configuration
Defaults can live in a `.mabed.toml` file at the repository root, which mabed reads before parsing flags.
```toml
strict = true
json = true
```

## Limits
Values reached through `index` with computed keys cannot be traced. Subchart values are checked inside each subchart.
