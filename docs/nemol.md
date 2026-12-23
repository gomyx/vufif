# nemol

nemol detects GitHub Actions steps whose `if:` condition is always true because it mixes `${{ }}` with plain text.

## Why
`if: ${{ matrix.os }} == 'linux'` is evaluated as a non-empty string, which counts as true. The step then runs on every leg. The syntax looks right, so the mistake survives review.

## Install
```sh
pip install nemol
```

## Usage
```sh
nemol .github/workflows/
nemol build.yml
```
```python
from pathlib import Path
from nemol import always_true_ifs

problems = list(always_true_ifs(Path(".github/workflows")))
print(len(problems), "problems")
```
A non-zero exit from nemol means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `nemol .github/workflows/` on a project that has the mistake:
```
build.yml:40:11  if: "${{ matrix.os }} == 'linux'" is a string and always truthy; wrap the whole condition
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | rewrite the condition as a single expression |
| `--include-jobs` | also check job-level if conditions |
| `--json` | output as JSON |

## In CI
nemol needs no network access and no running services, which makes it safe for locked-down build agents. nemol is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: nemol
      name: nemol
      entry: nemol .github/workflows/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nemol]`, so local runs and CI use the same settings.
```toml
[tool.nemol]
fix = true
include_jobs = true
json = true
```

## Limits
It models the GitHub expression syntax only. Third-party CI tools with similar syntax are not supported.
