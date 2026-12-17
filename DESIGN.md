# vahor design notes

These design notes explain why vahor keeps its key map report sorted, small and free of runtime dependencies.

Scope: key map for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NaN and Infinity are not valid JSON even though JavaScript can print them, so the parser treats that case explicitly.
