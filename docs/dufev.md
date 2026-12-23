# dufev

dufev audits Terraform state-moving changes by detecting renamed resources without a `moved` block.

## Why
Renaming `aws_s3_bucket.logs` to `aws_s3_bucket.access_logs` makes Terraform destroy and recreate it. For buckets and databases that means data loss. A `moved` block keeps the existing object.

## Install
```sh
pip install dufev
```

## Usage
```sh
dufev --base origin/main .
dufev --base v2.3.0 modules/storage
```
```python
from pathlib import Path
from dufev import missing_moved

problems = list(missing_moved(Path(".")))
print(len(problems), "problems")
```
When dufev detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `dufev --base origin/main .` reports:
```
storage.tf: aws_s3_bucket.logs renamed to aws_s3_bucket.access_logs with no moved block
```

## Options
| Flag | What it does |
|---|---|
| `--base REF` | git ref to compare against |
| `--kinds LIST` | only report these resource types |
| `--json` | output findings as JSON |

## In CI
Point dufev at a single file while editing, or at the repository root in CI to audit everything at once. dufev works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
dufev:
  stage: test
  script:
    - dufev --base origin/main .
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dufev]`, so local runs and CI use the same settings.
```toml
[tool.dufev]
base = "origin/main"
json = true
```

## Limits
Renames are matched by type and body similarity. Large edits during the rename may be reported as delete plus add.
