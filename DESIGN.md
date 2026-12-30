# wajep design notes

These design notes explain why wajep keeps its bigint sort report sorted, small and free of runtime dependencies.

Goals: bigint sort for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Key order is not significant, so canonical output needs an explicit sort, so the parser treats that case explicitly.
