# magap

magap is a linter that detects Storybook stories that render components with props the component does not accept.

## Why
Renamed props leave stories passing values nobody reads. The story renders a default state and looks fine. The check compares story args with component prop types.

## Install
```sh
npm install --save-dev magap
```

## Usage
```sh
magap src/
magap --tsconfig tsconfig.json src/components
```
```javascript
import { unknownArgs } from "magap";

const report = await unknownArgs("src");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps magap easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `magap src/` meets this mistake, the report reads:
```
src/components/Button.stories.tsx:18  arg "kind" is not a prop of Button (did you mean variant?)
```

## Options
| Flag | What it does |
|---|---|
| `--tsconfig FILE` | TypeScript config for prop types |
| `--json` | output findings as JSON |
| `--strict` | flag args set to undefined |

## In CI
A first run of magap on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. magap needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: magap
  run: magap src/
```

## Configuration
Defaults can live in a `.magaprc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "tsconfig": "tsconfig.json",
  "json": true,
  "strict": true
}
```

## Limits
It needs TypeScript prop types. PropTypes are read where possible.
