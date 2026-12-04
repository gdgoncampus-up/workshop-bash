# 03 — File management

**15 minutes · Slides 7–8**

Create a fresh workspace. If `mkdir` fails because the folder exists, choose another name and enter it before continuing. Check `pwd`.

```bash
cd ~
mkdir gdg-bash-workshop && cd gdg-bash-workshop
```

```bash
mkdir src docs logs reports
touch README.md src/main.py docs/notes.txt
ls -la
echo "# My First Project" > README.md
cat README.md
cp README.md docs/backup.md
mv src/main.py src/app.py
touch "my notes.txt"
touch temporary.txt
rm -i temporary.txt
```

`mkdir` creates directories; `touch` creates a file if absent; `cp` copies; `mv` moves or renames; `cat` displays text. `rmdir` removes an empty directory. Quote names containing spaces. `>` overwrites and `rm` generally bypasses Trash, so use only your practice folder.

## Mini exercise

Edit `docs/notes.txt` with any plain-text editor. Verify your project files using `ls` and `cat`.

Before the break, copy the three files from the repository's [practice/logs](../practice/logs/) directory into your workspace's `logs/` directory using your file manager. Alternatively, create the main sample log as shown in the next chapter.

[Next: Text processing](04-text-processing.md)
