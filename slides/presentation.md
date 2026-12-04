# Presentation — Markdown content

Text adaptation of the 15-slide deck. The [original PDF](../pdf/presentation.pdf) retains the designed layout. This Markdown file is an editable outline, not a pixel-identical slide build source.

## 01 — Bash: From Zero to Command Line Hero

GDG ON CAMPUS UNIVERSITY OF PRIMORSKA

A hands-on introduction to the command line

8 December 2026  |  18:00–20:00  |  RLab2

---

## 02 — What you will be able to do

WELCOME

Two hours. One workspace. Real tasks.

01  Navigate

Find your way around files, folders and projects.

02  Combine

Filter logs, count matches and save reports.

03  Automate

Write and run a small Bash script.

~30% explanation  /  ~70% hands-on practice

---

## 03 — Terminal ≠ shell ≠ operating system

18:05 • INTRODUCTION

The graphical interface and the command line are different ways to interact with a computer.

You

Enter commands

Terminal

Text interface

Shell (Bash)

Interprets commands

Programs / OS

Perform the work

Bash is a shell. Zsh is another shell. Linux is a kernel; Linux distributions provide an operating system.

---

## 04 — Your first commands

18:05 • INTRODUCTION

A command can have options and arguments.

ls

-la

Documents

COMMAND

OPTIONS

ARGUMENT

```bash
echo "Hello GDG!"
whoami
pwd
date
bash --version
```

Try all five commands.  
  
What does pwd tell you?

---

## 05 — Where am I?

18:15 • NAVIGATION

The file system is a hierarchy of directories and files.

```text
/
└── home/
    └── student/
        ├── Documents/
        └── Projects/
```

```text
/     Root directory
~     Home directory
.     Current directory
..    Parent directory
```

Absolute: /home/student/Projects    |    Relative: Projects

---

## 06 — Explore your computer

18:15 • NAVIGATION

Mini exercise: navigate, list, return.

```bash
cd ~
pwd
ls -la
cd ..
pwd
cd -
```

TRY IT YOURSELF

1. Enter an existing directory.  
2. Show your absolute path.  
3. Display hidden files.  
4. Return home.

Tab = autocomplete    ↑/↓ = history    Ctrl+C = interrupt

---

## 07 — Create your first project

18:35 • FILE MANAGEMENT

Work inside a fresh personal practice directory.

```bash
cd ~
mkdir gdg-bash-workshop && cd gdg-bash-workshop
mkdir src docs logs reports
touch README.md src/main.py docs/notes.txt
ls -la
```

If the folder already exists, choose another name and enter it before continuing.

---

## 08 — Manage files safely

18:35 • FILE MANAGEMENT

Create, read, copy, rename and delete.

```bash
echo "# My First Project" > README.md
cat README.md
cp README.md docs/backup.md
mv src/main.py src/app.py
touch "my notes.txt"
touch temporary.txt
rm -i temporary.txt
```

Be careful

Quote spaces.  
  
Check pwd.  
  
rm usually bypasses Trash.

Practice: edit docs/notes.txt using any plain-text editor.

---

## 09 — Take five minutes

18:50 • BREAK

18:50–18:55

Stretch. Ask questions.  
Get ready for log analysis.

Before we continue: make sure logs/app.log exists in your workshop folder.

---

## 10 — Let commands work together

18:55 • TEXT PROCESSING

A pipe passes standard output into the next command.

```bash
grep "ERROR" logs/app.log
```

Filter matching lines.

|  →

wc -l

Count lines.

2

```bash
grep "ERROR" logs/app.log | wc -l
```

>  overwrite output       >>  append output       &&  run next if successful

---

## 11 — Become a log detective

18:55 • TEXT PROCESSING

Fictional application logs — what went wrong?

```text
INFO Application started
ERROR Database unavailable
INFO User logged in
WARNING Disk space low
ERROR Connection timed out
```

LIVE TASK

Find errors.  
Count matching lines.  
Inspect the last three entries.  
Save an error report.

```bash
grep "ERROR" logs/app.log > reports/errors.txt
```

---

## 12 — Write your first Bash script

19:15 • SCRIPTING

A script is a file of commands you can run again.

HELLO.SH

```bash
#!/usr/bin/env bash
name=${1:-GDG}
echo "Hello $name!"
pwd
```

RUN IN THE TERMINAL

```bash
bash hello.sh Alice
Hello Alice!
```

Shebang • variable • quoted expansion • first argument ($1)

---

## 13 — Automate a useful task

19:15 • SCRIPTING

Use a condition to check that the log exists.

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

REPORT.SH

-f checks for a regular file.  
  
Run the script again with a different log path in the code.

```bash
bash report.sh
Number of errors:
2
```

---

## 14 — Choose your challenge

19:35 • CHALLENGES

20 minutes • individually or in pairs • hints are available

01  Beginner

File System Explorer  
  
Organize directories, write a file and copy it to a backup.

02  Intermediate

The Log Detective  
  
Filter and count log entries; generate a report.

03  Advanced

Automate Everything  
  
Build a reusable analyzer script with input validation.

Open 03-Practical-Challenges. You do not need to complete all three.

---

## 15 — Next stop: Git & GitHub

19:55 • CLOSING

Monday, 14 December 2026  |  19:00  |  RLab3

Today: Bash

Navigate projects, manage files and understand command syntax.

Next: Git & GitHub

Track changes, collaborate and work with pull requests.

Questions? What can you do now that you could not do before?
