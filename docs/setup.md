# Setup guide

Before the workshop (18:00–20:00, RLab2). Bring a laptop or use a prepared lab computer. No GitHub account or previous Linux experience is required.

## 1. Choose your environment

| **Platform** | **What to do**                                                                                                                                                                 |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Windows      | Install Git for Windows from https://git-scm.com/download/win; open Git Bash from Start. Existing WSL also works. Do not use Command Prompt or PowerShell for these exercises. |
| macOS        | Open Terminal (Applications \> Utilities), then type bash and press Enter. The default shell may be Zsh.                                                                       |
| Linux        | Open Terminal, type bash if necessary. Most distributions already have Bash.                                                                                                   |
| Faculty lab  | Use the Bash environment prepared by the team. Ask an assistant if you cannot open it.                                                                                         |

## 2. Verify your setup

```bash
bash --version
echo "Hello GDG!"
pwd
ls
```

You should see a Bash version, Hello GDG!, your current directory and its contents. Do not type a displayed \$ prompt. On Git Bash, Ctrl+C interrupts a command; use the terminal menu or Shift+Insert to paste if needed.

## 3. Prepare the practice files

Download the repository using **Code → Download ZIP** and extract it (do not work inside the ZIP). Keep the [practice/logs](../practice/logs/) folder available. During the workshop you will create a fresh gdg-bash-workshop folder; the instructor will show you how to copy the logs into it or create the main sample log manually.

**Use any plain-text editor. Save scripts as .sh (not .sh.txt), UTF-8, with LF line endings. On Windows, run scripts with bash filename.sh. No administrator access is needed during the workshop.**
