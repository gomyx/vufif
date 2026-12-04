# vufif design notes

These design notes explain why vufif keeps its label schema scan report sorted, small and free of runtime dependencies.

Covers label schema scan for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build arguments declared before FROM are only visible to FROM lines, so this case is handled explicitly.
