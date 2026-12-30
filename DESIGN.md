# newif design notes

These design notes explain why newif keeps its lease report report sorted, small and free of runtime dependencies.

Goals: lease report for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Daylight-saving transitions can skip or repeat a scheduled hour, so the parser treats that case explicitly.
