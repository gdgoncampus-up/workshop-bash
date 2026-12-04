# Challenge 2 — The Log Detective

**Intermediate** · Investigate a fictional application experiencing technical difficulties. Work from your workspace, with `logs/app.log` in place.

- [ ] Display all lines containing `ERROR`.
- [ ] Count how many `ERROR` lines are present.
- [ ] Display all `WARNING` lines.
- [ ] Show the last three log entries.
- [ ] Save only `ERROR` entries into `reports/errors.txt`. Create `reports/` if needed.
- [ ] Find all `.txt` files anywhere under your workspace.

## Expected result

```text
ERROR Database unavailable
ERROR Connection timed out
```

There are 2 ERROR lines and 1 WARNING line. Your report must contain only the two ERROR lines.

## Hints

Use `grep`, `wc -l`, `tail`, `>`, `mkdir -p` and `find`. A pipe connects the standard output of one command to the standard input of another.

## Bonus

Repeat for `logs/healthy.log` (copy it from [practice](../practice/logs/) first). What should the report contain if there are no matching errors? Explore `sort` and `uniq`.
