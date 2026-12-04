# Challenge 3 — Automate Everything

**Advanced for this workshop** · You receive a new application log daily. Create a reusable script instead of manually searching it.

- [ ] Create `analyze.sh`.
- [ ] Accept a log file path as the first argument.
- [ ] Check that it is a readable regular file; print a useful message and exit nonzero if missing or invalid.
- [ ] Create `reports/` if necessary.
- [ ] Save all `ERROR` lines into `reports/errors.txt`.
- [ ] Print the number of ERROR lines and report location.
- [ ] Handle a valid log with zero ERROR lines: produce an empty report and zero count.

## Test cases

| Command from workspace | Expected behavior |
| --- | --- |
| `bash analyze.sh logs/app.log` | 2 errors; both lines in report |
| `bash analyze.sh logs/healthy.log` | 0 errors; empty report |
| `bash analyze.sh missing.log` | Helpful message; nonzero exit status |
| `bash analyze.sh` | Usage / missing path message; nonzero exit status |

Copy `healthy.log` from [practice](../practice/logs/) if needed. Inspect the report after each valid run; it is overwritten by design. Do not use the report itself as the input file.

## Hints

Use `"$1"`, `[ -f "$file" ]`, `[ -r "$file" ]`, `mkdir -p`, `grep`, `wc -l` and `$(...)`. `grep` status 1 means no matches, not a read error; status greater than 1 indicates an error. Ask for help if needed.

## Bonus

Accept a directory of log files, count ERROR and WARNING lines separately and generate timestamped reports. Consult documentation on loops and date formatting.
