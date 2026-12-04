# 04 — Pipes, redirection and text processing

**20 minutes · Slides 10–11**

Run commands from the fresh workspace in chapter 3. If you have not copied the sample data, create the main log (only in this disposable workspace):

```bash
printf '%s\n' \
  'INFO Application started' \
  'ERROR Database unavailable' \
  'INFO User logged in' \
  'WARNING Disk space low' \
  'ERROR Connection timed out' > logs/app.log
```

A pipe (`|`) connects standard output to the next command's standard input. `>` redirects output and overwrites a file; `>>` appends; `&&` runs the next command only if the previous one succeeds.

```bash
cat logs/app.log
grep "ERROR" logs/app.log
grep "ERROR" logs/app.log | wc -l
tail -n 3 logs/app.log
head -n 2 logs/app.log
grep "ERROR" logs/app.log > reports/errors.txt
cat reports/errors.txt
find . -type f -name "*.md"
```

Predict the count before running the pipeline. There are two matching lines. `grep -c "ERROR" logs/app.log` also counts them. Optionally explore `sort` and `uniq` (which removes adjacent duplicates).

[Next: Scripting](05-scripting.md)
