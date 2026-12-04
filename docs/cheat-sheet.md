# Command cheat sheet

[Printable PDF](../pdf/cheat-sheet.pdf)

| **Command / syntax**                  | **What it does / example**                           |
|---------------------------------------|------------------------------------------------------|
| pwd · ls · ls -la                     | Show location; list files; include hidden files.     |
| cd ~ · cd .. · cd -                   | Home; parent directory; previous directory.          |
| / · ~ · . · ..                        | Root; home; current directory; parent.               |
| mkdir -p docs/logs                    | Create nested directories.                           |
| touch notes.txt · cat notes.txt       | Create an empty file if absent; read it.             |
| cp a.txt backup/                      | Copy a file into a directory.                        |
| mv old.txt new.txt                    | Rename or move a file.                               |
| rm -i temp.txt · rmdir empty          | Delete with confirmation; remove an empty directory. |
| echo "hello" \> a.txt · \>\>          | Write (overwrite); append instead.                   |
| grep "ERROR" logs/app.log             | Show matching lines.                                 |
| wc -l · head -n 3 · tail -n 3         | Count lines; first three; last three.                |
| find . -type f -name "\*.txt"         | Find text files below current directory.             |
| grep "ERROR" logs/app.log \| wc -l    | Pipe matching lines into a line counter.             |
| mkdir demo && cd demo                 | Run second command only if first succeeds.           |
| name="GDG" · echo "\$name"            | Assign a variable (no spaces around =); expand.      |
| bash hello.sh · chmod +x hello.sh     | Run script; grant execute permission on Unix.        |
| \$1 · \$(command) · \[ -f "\$file" \] | First argument; capture output; regular-file test.   |
| man ls · ls --help · help cd          | Help (availability varies); Bash built-in help.      |

## Shortcuts and safety

Tab = autocomplete; ↑ / ↓ = history; Ctrl+C = interrupt; Ctrl+L = clear; Ctrl+R = search history. Quote paths containing spaces. Check pwd before deleting or overwriting files. Work only in your practice directory; rm usually bypasses Trash.
