# bebuf

bebuf checks Bitbucket Pipelines files for steps that set a `caches` name no definition provides.

## Why
Custom caches must be declared under `definitions.caches`. A misspelled name is accepted and simply never cached, so builds stay slow. The check lists each unknown cache with the defined ones.

## Install
```sh
npm install -g bebuf
```

## Usage
```sh
bebuf bitbucket-pipelines.yml
bebuf --builtin-only bitbucket-pipelines.yml
```
```typescript
import { unknownCaches } from "bebuf";

for (const f of await unknownCaches("bitbucket-pipelines.yml")) {
  console.warn(f.rule, f.location, f.message);
}
```
Problems make bebuf exit with 1, and the summary line at the end counts them by rule. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `bebuf bitbucket-pipelines.yml` that catches the mistake shows:
```
bitbucket-pipelines.yml:27  step "Build" uses cache "gradel", which is neither built-in nor defined
```

## Options
| Flag | What it does |
|---|---|
| `--builtin-only` | flag custom caches entirely |
| `--unused` | also report defined caches no step uses |
| `--json` | output findings as JSON |

## In CI
bebuf works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, bebuf gives the same answer on a laptop and on a build server.
```yaml
bebuf:
  stage: test
  script:
    - bebuf bitbucket-pipelines.yml
```

## Configuration
Defaults can live in a `.bebufrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "builtin_only": true,
  "unused": true,
  "json": true
}
```

## Limits
Pipes and their internal caching are not examined. It reads only this one file.
