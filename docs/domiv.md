# domiv

domiv checks Python `subprocess` calls that pass `shell=True` with strings built from variables.

## Why
`subprocess.run(f"convert {name}", shell=True)` lets a crafted file name run commands. A list of arguments without the shell removes the risk. The check traces f-strings, `%` and `+` concatenation.

## Install
```sh
python -m pip install --user domiv
```

## Usage
```sh
domiv src/
domiv --all-shell scripts/
```
```python
from domiv import shell_injection

for f in shell_injection("src"):
    print(f"{f.path}:{f.line} {f.message}")
```
When domiv detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `domiv src/` that catches the mistake shows:
```
src/media/thumbs.py:19  subprocess.run(f"convert {path} ...", shell=True) builds a command from a variable
```

## Options
| Flag | What it does |
|---|---|
| `--all-shell` | flag every shell=True call |
| `--json` | output findings as JSON |
| `--format sarif` | write a SARIF report |

## In CI
Point domiv at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, domiv gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: domiv
      name: domiv
      entry: domiv src/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.domiv]`, so local runs and CI use the same settings.
```toml
[tool.domiv]
all_shell = true
json = true
```

## Limits
Values cleaned with shlex.quote are accepted. Commands built across functions are not traced.
