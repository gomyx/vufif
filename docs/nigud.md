# nigud

nigud is a validator that detects YAML merge keys (`<<`) whose target is a list or scalar instead of a mapping.

## Why
The merge key only works with a mapping or a list of mappings. Some parsers silently ignore a bad target, while others crash at load time. The mistake usually shows up only when a different service reads the same file.

## Install
```sh
pip install nigud
```

## Usage
```sh
nigud ci/*.yml
nigud --parser ruamel settings.yaml
```
```python
from nigud import bad_merges

for f in bad_merges("settings.yaml"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make nigud exit with 1, and the summary line at the end counts them by rule. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `nigud ci/*.yml` meets this mistake, the report reads:
```
settings.yaml:31:5  merge key `<<` points at a sequence (line 8); expected a mapping
```

## Options
| Flag | What it does |
|---|---|
| `--parser NAME` | mimic pyyaml or ruamel loading rules |
| `--allow-list-of-maps` | accept a list of mappings as a merge target |
| `--quiet` | print only the count of problems |

## In CI
Most teams run nigud as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. nigud works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: nigud
  run: nigud ci/*.yml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nigud]`, so local runs and CI use the same settings.
```toml
[tool.nigud]
parser = "ruamel"
allow_list_of_maps = true
quiet = true
```

## Limits
It follows aliases inside one document only. Merge keys built from templating tools are not expanded first.
