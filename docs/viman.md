# viman

viman audits Django migration folders for two migrations that share the same parent, which breaks `migrate`.

## Why
When two branches each add a migration, Django finds two leaf nodes and refuses to run. The error surfaces after merge, often in CI for an unrelated change. Detecting conflicts on the branch is quicker.

## Install
```sh
python -m pip install --user viman
```

## Usage
```sh
viman .
viman --app billing myproject/
```
```python
import viman

report = viman.leaf_conflicts(".")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps viman easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `viman .` on a project that has the mistake:
```
billing/migrations: 0019_invoice_due and 0019_invoice_tax both depend on 0018_refunds
```

## Options
| Flag | What it does |
|---|---|
| `--app NAME` | only check one app |
| `--base REF` | compare against another git ref |
| `--json` | output findings as JSON |

## In CI
viman is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point viman at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
viman:
  stage: test
  script:
    - viman .
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.viman]`, so local runs and CI use the same settings.
```toml
[tool.viman]
app = "billing"
json = true
```

## Limits
It reads migration files without importing Django. Squashed migrations are followed through `replaces`.
