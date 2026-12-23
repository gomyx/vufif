# lepus

lepus is a linter that detects CircleCI configs that reference orbs by a floating version like `@volatile` or a major-only pin.

## Why
Orbs are third-party code that runs with your secrets. A floating version means the next orb release runs automatically in your pipeline. Pinning to an exact version makes changes reviewable.

## Install
```sh
bundle add lepus --group development
```

## Usage
```sh
lepus .circleci/config.yml
lepus --allow-major .circleci/
```
```ruby
require "lepus"

Lepus.floating_orbs(".circleci/config.yml").each do |f|
  puts "#{f.path}:#{f.line} #{f.message}"
end
```
Problems make lepus exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `lepus .circleci/config.yml` that catches the mistake shows:
```
.circleci/config.yml:4  orb node: circleci/node@5 is pinned to a major version only
```

## Options
| Flag | What it does |
|---|---|
| `--allow-major` | accept major-only pins for certified orbs |
| `--allow ORB` | trust a specific orb namespace |
| `--json` | output findings as JSON |

## In CI
lepus needs no network access and no running services, which makes it safe for locked-down build agents. Because it only parses the files, lepus gives the same answer on a laptop and on a build server.
```yaml
lepus:
  stage: test
  script:
    - lepus .circleci/config.yml
```

## Configuration
Defaults can live in a `.lepus.toml` file at the repository root, which lepus reads before parsing flags.
```toml
allow_major = true
json = true
```

## Limits
It does not resolve which version a floating pin points to today. Private orbs are treated like public ones.
