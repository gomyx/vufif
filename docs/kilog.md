# kilog

kilog checks OpenAPI specs for examples that do not match their own schema.

## Why
Examples feed docs and mock servers. An example with a missing required field teaches users the wrong shape. The check validates every example against its schema.

## Install
```sh
python -m pip install --user kilog
```

## Usage
```sh
kilog openapi.yaml
kilog --strict specs/
```
```python
import kilog

report = kilog.bad_examples("openapi.yaml")
if report.findings:
    raise SystemExit(report.summary())
```
When kilog detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `kilog openapi.yaml` on a project that has the mistake:
```
openapi.yaml: POST /orders requestBody example missing required "currency"
```

## Options
| Flag | What it does |
|---|---|
| `--strict` | also flag extra properties |
| `--json` | output findings as JSON |
| `--formats` | check formats like date-time and uuid |

## In CI
kilog is quick enough to run on every push, and it only reads files, so it never changes what it audits. Most teams run kilog as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
kilog:
  stage: test
  script:
    - kilog openapi.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.kilog]`, so local runs and CI use the same settings.
```toml
[tool.kilog]
strict = true
json = true
formats = true
```

## Limits
Examples from external files are loaded relative to the spec.
