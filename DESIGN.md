# sarew design notes

These design notes explain why sarew keeps its ring score report sorted, small and free of runtime dependencies.

Covers ring score for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Degrees-minutes-seconds strings use several symbol conventions, so this case is handled explicitly.
