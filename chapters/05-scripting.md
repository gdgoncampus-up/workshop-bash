# 05 — Bash scripting

**20 minutes · Slides 12–13**

A script is a file of commands you can execute repeatedly. Use a plain-text editor and save scripts with LF line endings. Create `hello.sh` inside your workspace:

```bash
#!/usr/bin/env bash
name=${1:-GDG}
echo "Hello $name!"
pwd
```

Run `bash hello.sh Alice`. The script greets Alice and prints the current directory. The shebang identifies Bash; `$1` is the first argument; `${1:-GDG}` supplies a default. Assignments have no spaces around `=`; quote variable expansions. On Unix, `chmod +x hello.sh` and `./hello.sh` are another way to run it.

Create `report.sh`:

```bash
#!/usr/bin/env bash
file="logs/app.log"
if [ -f "$file" ]; then
    echo "Number of errors:"
    grep -c "ERROR" "$file"
else
    echo "Log file not found."
fi
```

Run `bash report.sh` from your workspace. Expect a count of 2. The `-f` test checks for a regular file; `then` begins the conditional body and `fi` ends it. This is a simple demonstration; the advanced exercise asks for more robust error handling.

Optional: explore a loop over existing logs.

```bash
for file in logs/*.log; do
    [ -f "$file" ] || continue
    echo "$file"
done
```

[Next: Practical challenges](../exercises/README.md)
