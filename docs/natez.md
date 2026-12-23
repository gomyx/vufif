# natez

natez checks `Cargo.lock` files for crates present in two or more major versions.

## Why
Two majors of the same crate double compile time and binary size. Types from one version also do not match the other, which causes confusing errors. The check lists each duplicate and who pulls it in.

## Install
```sh
cargo install natez
```

## Usage
```sh
natez Cargo.lock
natez --why tokio Cargo.lock
```
```rust
let findings = natez::duplicate_majors("Cargo.lock")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps natez easy to wire into scripts. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `natez Cargo.lock` on a project that has the mistake:
```
syn 1.0.109 and 2.0.48 both present; 1.x pulled in by derive_more 0.99
```

## Options
| Flag | What it does |
|---|---|
| `--why CRATE` | print the dependency path for one crate |
| `--json` | output findings as JSON |
| `--allow CRATE` | ignore a known duplicate |

## In CI
A first run of natez on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Point natez at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: natez
      name: natez
      entry: natez Cargo.lock
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.natez.toml` file at the repository root, which natez reads before parsing flags.
```toml
why = "tokio"
json = true
```

## Limits
It reads the lockfile only, so build features are not considered.
