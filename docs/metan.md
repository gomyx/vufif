# metan

metan checks CSS for `!important` used outside utility layers.

## Why
Each `!important` forces the next fix to use another one. Over time specificity battles make styles hard to change. The check lists them and where they are allowed.

## Install
```sh
npm install --save-dev metan
```

## Usage
```sh
metan src/styles
metan --allow-layer utilities dist/
```
```javascript
import { importantUse } from "metan";

const report = await importantUse("src/styles");
process.exitCode = report.findings.length ? 1 : 0;
```
metan exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `metan src/styles` that catches the mistake shows:
```
src/styles/modal.css:31  color: red !important outside the utilities layer
```

## Options
| Flag | What it does |
|---|---|
| `--allow-layer NAME` | cascade layer where !important is fine |
| `--json` | output findings as JSON |
| `--max N` | fail only when the count goes above N |

## In CI
metan needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run metan as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: metan
  run: metan src/styles
```

## Configuration
Defaults can live in a `.metanrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "allow_layer": "utilities",
  "json": true
}
```

## Limits
Inline styles in templates are not scanned.
