# Challenge 1 — File System Explorer

**Beginner** · Organize a new project without a graphical file manager.

Start inside your fresh workspace. Check `pwd`.

- [ ] Create a directory called `challenge`.
- [ ] Inside it, create `documents`, `images` and `backup` subdirectories.
- [ ] Create `documents/notes.txt` and write your name into it.
- [ ] Copy `notes.txt` into `backup`.
- [ ] Rename the copy to `notes-backup.txt`.
- [ ] Display the contents of the copied file.
- [ ] Verify the original still exists and return to the workshop directory.

## Expected result

```text
challenge/
├── documents/
│   └── notes.txt
├── images/
└── backup/
    └── notes-backup.txt
```

Both files contain your name. The original remains in `documents/`.

## Hints

Use `mkdir`, `cd`, `echo`, `>`, `cp`, `mv`, `cat` and `ls`. Relative paths depend on your location.

## Bonus

Create a file named `my notes.txt` inside `documents`, then copy it into `backup`. What happens if you omit the quotes?
