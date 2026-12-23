# zeroz

zeroz checks Docker Compose files for host ports that two services publish at once.

## Why
Two services bound to host port 8080 make `docker compose up` fail on the second one. In larger files spread over overrides, the clash is not obvious. The check lists each port and the services that claim it.

## Install
```sh
go install codeberg.org/zeroz/zeroz@latest
```

## Usage
```sh
zeroz compose.yaml
zeroz -f compose.yaml -f compose.override.yaml
```
```go
findings, err := zeroz.PortClashes("compose.yaml")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from zeroz means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `zeroz compose.yaml` reports:
```
compose.yaml:44  host port 5432 published by "db" and "db-replica"
```

## Options
| Flag | What it does |
|---|---|
| `-f FILE` | compose files to merge |
| `--ip` | treat ports bound to different host IPs as distinct |
| `--json` | output findings as JSON |

## In CI
Point zeroz at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run zeroz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
zeroz:
  stage: test
  script:
    - zeroz compose.yaml
```

## Configuration
Defaults can live in a `.zeroz.toml` file at the repository root, which zeroz reads before parsing flags.
```toml
f = "compose.yaml"
ip = true
json = true
```

## Limits
Ports from environment variables are reported as unknown. Ranges are expanded before comparing.
