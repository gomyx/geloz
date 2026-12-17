# geloz design notes

These design notes explain why geloz keeps its caa diff report sorted, small and free of runtime dependencies.

Covers caa diff for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcard records do not match names that exist with other types, so this case is handled explicitly.
