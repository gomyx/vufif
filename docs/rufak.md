# rufak

rufak is a linter that checks OpenAPI documents for operations missing an `operationId` or using duplicates.

## Why
Code generators name client methods after operationId. Missing or repeated IDs produce names like `getUsers1` or fail generation. The check lists each problem path and method.

## Install
```sh
python -m pip install --user rufak
```

## Usage
```sh
rufak openapi.yaml
rufak specs/*.yaml
```
```python
import rufak

report = rufak.operation_ids("openapi.yaml")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps rufak easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `rufak openapi.yaml` on a project that has the mistake:
```
openapi.yaml: GET /users/{id} and GET /accounts/{id} both use operationId "getById"
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--style NAME` | require camel or snake case ids |
| `--merge` | resolve external refs first |

## In CI
Point rufak at a single file while editing, or at the repository root in CI to audit everything at once. rufak is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: rufak
  run: rufak openapi.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.rufak]`, so local runs and CI use the same settings.
```toml
[tool.rufak]
json = true
merge = true
```

## Limits
It checks names only, not whether they are descriptive.
