# pepil

pepil is a validator that detects Rails strong parameter calls that `permit!` everything.

## Why
`params.permit!` allows mass assignment of any attribute, including admin flags. It is often added to fix a failing form quickly. The check flags each use.

## Install
```sh
bundle add pepil --group development
```

## Usage
```sh
pepil app/controllers
pepil app/
```
```ruby
require "pepil"

Pepil.permit_all("app/controllers").each do |f|
  puts "#{f.path}:#{f.line} #{f.message}"
end
```
When pepil detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `pepil app/controllers` reports:
```
app/controllers/users_controller.rb:44  params.require(:user).permit! allows every attribute
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--format sarif` | write a SARIF report |
| `--allow FILE` | accept a controller you have reviewed |

## In CI
pepil is quick enough to run on every push, and it only reads files, so it never changes what it audits. A first run of pepil on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: pepil
  run: pepil app/controllers
```

## Configuration
Defaults can live in a `.pepil.toml` file at the repository root, which pepil reads before parsing flags.
```toml
json = true
```

The report only names locations and rules; pepil never prints file contents beyond the short excerpt shown.

## Limits
Uses through helper methods are traced within one file.
