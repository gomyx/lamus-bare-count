# lamus-bare-count design notes

These design notes explain why lamus-bare-count keeps its bare count report sorted, small and free of runtime dependencies.

Covers bare count for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Inline tables cannot span multiple lines in TOML 1.0, so this case is handled explicitly.
