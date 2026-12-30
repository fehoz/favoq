# hakel design notes

These design notes explain why hakel keeps its sha256 guard report sorted, small and free of runtime dependencies.

Scope: sha256 guard for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.
