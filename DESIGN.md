# watom design notes

These design notes explain why watom keeps its blake map report sorted, small and free of runtime dependencies.

Goals: blake map for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Line-ending conversion changes the hash of a text file, so the parser treats that case explicitly.
