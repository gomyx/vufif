# tetef

tetef checks `docker-bake.hcl` files for targets that inherit from undefined targets.

## Why
Bake files grow big in monorepos, and a renamed base target breaks every child. The error shows up only when someone builds the child target. Resolving inheritance up front catches the mistake.

## Install
```sh
cargo install tetef
```

## Usage
```sh
tetef docker-bake.hcl
tetef --file bake/*.hcl
```
```rust
let findings = tetef::missing_inherits("docker-bake.hcl")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
tetef exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `tetef docker-bake.hcl` that catches the mistake shows:
```
docker-bake.hcl:42  target "api" inherits "base-python", which is not defined
```

## Options
| Flag | What it does |
|---|---|
| `--file GLOB` | bake files to merge |
| `--cycles` | report inheritance cycles |
| `--json` | emit JSON |

## In CI
tetef needs no network access and no running services, which makes it safe for locked-down build agents. Point tetef at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: tetef
  run: tetef docker-bake.hcl
```

## Configuration
Defaults can live in a `.tetef.toml` file at the repository root, which tetef reads before parsing flags.
```toml
file = "bake/*.hcl"
cycles = true
json = true
```

## Limits
Variables and functions are evaluated with default values only. Remote bake definitions are skipped.
