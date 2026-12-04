# 02 — File system navigation

**20 minutes · Slides 5–6**

| Symbol | Meaning |
| --- | --- |
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |
| `cd -` | Return to previous directory |

An absolute path starts at the root, e.g. `/home/student/Projects` on Linux. A relative path starts from your current directory, e.g. `Projects`. Your real home directory may differ on macOS and Git Bash.

```bash
cd ~
pwd
ls -la
cd ..
pwd
cd -
```

`ls -l` shows details, `ls -a` includes hidden files, and `cd` changes directory. Use `man ls` or `ls --help` where available; `help cd` explains the Bash built-in. Try `history` and `clear` as well.

## Mini exercise

1. Enter an existing directory.
2. Show your absolute path.
3. Display hidden files.
4. Return home.

[Next: File management](03-file-management.md)
