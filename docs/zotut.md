# zotut

zotut is a validator that detects `.env.example` and docs that list environment variables the app no longer reads.

## Why
Old variables in examples waste time for new developers and suggest features that are gone. They pile up after refactors. The check compares the example file with variables read in code.

## Install
```sh
python -m pip install --user zotut
```

## Usage
```sh
zotut .env.example --src src/
zotut --src app/ config/.env.sample
```
```python
from zotut import stale_env_keys

for f in stale_env_keys(".env.example"):
    print(f"{f.path}:{f.line} {f.message}")
```
A non-zero exit from zotut means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `zotut .env.example --src src/` on a project that has the mistake:
```
.env.example:14  REDIS_SENTINEL_HOSTS is not read anywhere under src/
```

## Options
| Flag | What it does |
|---|---|
| `--src DIR` | code to scan |
| `--json` | output findings as JSON |
| `--patterns FILE` | extra ways your code reads variables |

## In CI
Because it only parses the files, zotut gives the same answer on a laptop and on a build server. zotut is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: zotut
  run: zotut .env.example --src src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zotut]`, so local runs and CI use the same settings.
```toml
[tool.zotut]
src = "src/"
json = true
```

## Limits
Variables read by third-party libraries look unused unless listed.
