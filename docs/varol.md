# varol

varol checks Jupyter notebooks committed with outputs, execution counts out of order or large embedded images.

## Why
Outputs bloat diffs and can leak data from real runs. Out-of-order execution counts show the notebook was not run top to bottom. The check reports each issue per notebook.

## Install
```sh
pip install varol
```

## Usage
```sh
varol notebooks/
varol --max-output 200KB analysis.ipynb
```
```python
from pathlib import Path
from varol import notebook_hygiene

problems = list(notebook_hygiene(Path("notebooks")))
print(len(problems), "problems")
```
varol returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `varol notebooks/` on a tree with this mistake prints a line like:
```
notebooks/churn.ipynb: cell 14 output 3.1 MB (embedded PNG); execution counts out of order at cell 9
```

## Options
| Flag | What it does |
|---|---|
| `--max-output SIZE` | largest allowed output per cell |
| `--json` | output findings as JSON |
| `--strip` | remove outputs in place |

## In CI
Because it only parses the files, varol gives the same answer on a laptop and on a build server. A first run of varol on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
varol:
  stage: test
  script:
    - varol notebooks/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.varol]`, so local runs and CI use the same settings.
```toml
[tool.varol]
max_output = "200KB"
json = true
strip = true
```

## Limits
It reads notebook JSON only and does not run cells.
