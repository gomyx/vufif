# kasob

kasob is a linter that detects JUnit tests using `Thread.sleep` to wait for results.

## Why
Sleeps make tests slow and still flaky on busy CI machines. Polling with a timeout gives faster and steadier tests. The check lists each sleep in test sources.

## Install
```sh
curl -fsSLo kasob.jar https://repo1.maven.org/maven2/dev/kasob/kasob-cli/1.4.0/kasob-cli-1.4.0.jar
```

## Usage
```sh
kasob src/test/java
kasob --min-ms 100 src/
```
```java
var report = Kasob.sleepyTests(Path.of("src/test/java"));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
Problems make kasob exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `kasob src/test/java` that catches the mistake shows:
```
CheckoutIT.java:77  Thread.sleep(3000) used to wait for async work
```

## Options
| Flag | What it does |
|---|---|
| `--min-ms N` | ignore sleeps shorter than this |
| `--json` | output findings as JSON |
| `--kotlin` | also scan Kotlin test files |

## In CI
Most teams run kasob as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. A first run of kasob on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
kasob:
  stage: test
  script:
    - kasob src/test/java
```

## Configuration
Defaults can live in a `.kasob.toml` file at the repository root, which kasob reads before parsing flags.
```toml
min_ms = 100
json = true
kotlin = true
```

## Limits
It cannot tell whether a sleep is the only option. Treat findings as review prompts.
