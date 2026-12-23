# tulug

tulug checks Woodpecker and Drone pipeline files for steps that set `privileged: true`.

## Why
Privileged containers can reach the host kernel and other builds on the same agent. Steps copied from Docker-in-Docker examples often keep the flag without needing it. Listing them gives a short review list.

## Install
```sh
python -m pip install --user tulug
```

## Usage
```sh
tulug .woodpecker.yml
tulug .drone.yml .woodpecker/
```
```python
from tulug import privileged_steps

for f in privileged_steps(".woodpecker.yml"):
    print(f"{f.path}:{f.line} {f.message}")
```
When tulug detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `tulug .woodpecker.yml` on a project that has the mistake:
```
.drone.yml:34  step "publish" runs privileged; only docker build steps usually need this
```

## Options
| Flag | What it does |
|---|---|
| `--allow-image IMG` | accept privileged mode for a specific image |
| `--volumes` | also flag host path volume mounts |
| `--json` | output findings as JSON |

## In CI
A first run of tulug on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. tulug is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
tulug:
  stage: test
  script:
    - tulug .woodpecker.yml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tulug]`, so local runs and CI use the same settings.
```toml
[tool.tulug]
volumes = true
json = true
```

## Limits
Server-side trusted repo settings are not visible to the tool. It checks the file only.
