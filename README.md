# Vision AI

A desktop agent that works on your files, runs commands and controls your screen, with the AI model
you choose. It comes with Vision CLI for the terminal.

## What it does

- **Tasks:** streaming chat with a live plan, grouped steps, screenshots, attachments, `@file` and
  `/skill` suggestions, message editing with file restore, pinning, archiving and full-text search
- **Modes:** Ask first, Auto and Plan, for each task (Shift+Tab in the message box), and Full access
- **Models:** Anthropic, Gemini, OpenAI, OpenRouter, Groq, Ollama, LM Studio or any compatible server,
  chosen from a list, changeable during a task, with a default for each kind of task
- **Quick window:** Option+Space (Alt+Space) opens a small window over any app. It can include a
  picture of the window you were using, and nothing else on the screen
- **Voice:** hold the microphone button to talk. Speech becomes text on this computer
- **Playbooks:** steps you reuse, started with `/name` or on a schedule
- **Privacy:** a local mode that contacts no other computer, a log of every request the app makes,
  locked folders, and encrypted sync of preferences and playbooks
- **File undo:** files the agent moves or deletes can be put back with Cmd+Option+Z (Ctrl+Alt+Z)
- **Workspace:** progress, change review with undo, git commits, code editor, terminal, preview of
  local web apps, and screen history
- **Agent tools:** files, commands, desktop control, web pages, web search (with your own Tavily or
  Brave key), parallel research subtasks, questions, reminders and memory
- **Proof:** with "Prove it works" on, the agent has to use your app or run tests, shows before and
  after pictures, and keeps working until its check passes
- **UI tests:** steps that worked are saved in `.vision/ui-tests` and can be run again
- **Bug recording:** record your clicks in another app and hand them to the agent. What you type is
  counted and never saved
- **Separate copies:** a task can work on its own branch in its own folder, then be merged or become
  a draft pull request
- **GitHub:** start from an issue, open a draft pull request, and fix failed GitHub Actions jobs
- **Cost:** an estimate for each task, a limit that pauses it, and an automatic choice between a
  cheap and a strong model
- **Extensions:** skills, MCP connectors and scheduled tasks

| Shortcut | Action |
| --- | --- |
| Option/Alt+Space | Quick window, from any app |
| Ctrl/Cmd+K | Search tasks, projects and files |
| Ctrl/Cmd+N | New task |
| Ctrl/Cmd+O | Open a folder |
| Ctrl/Cmd+B | Show or hide the sidebar |
| Ctrl/Cmd+J | Show or hide the workspace |
| Esc | Stop the running task |


**[Download the latest version](https://github.com/GarvitDeveloper/vision-releases/releases/latest)**


| System | File |
| --- | --- |
| Mac with Apple silicon (M1 or newer) | `Vision-<version>-arm64.dmg` |
| Mac with an Intel processor | `Vision-<version>-x64.dmg` |
| Windows 10 or 11 | `Vision-<version>-x64-setup.exe` |
| Debian, Ubuntu | `vision_<version>_amd64.deb` |
| Other Linux | `Vision-<version>-x86_64.AppImage` |

Everything the app needs is inside. You do not need Python or any other program.

## Install on Windows

You need 64-bit Windows 10 or 11. These steps have not been tried on a real Windows computer yet.

1. Download `Vision-1.7.0-x64-setup.exe` from the project's
   [Releases](https://github.com/GarvitDeveloper/vision-releases/releases) page.
2. Open it. The installer is not signed, so Windows may show "Windows protected your PC". If you
   downloaded it from the page above, choose **More info**, then **Run anyway**.
3. Keep **Add the vision command to the terminal** ticked if you want the CLI. It installs for your
   user only and needs no administrator.
4. Start **Vision AI** from the Start menu. For the CLI, open a new terminal and run `vision`.

To remove it, use Settings, Apps, Installed apps.

## Install on Mac
You must have a Mac with Apple silicon (M1 or newer).

Download `Vision-<version>-arm64.dmg` from the [Releases](https://github.com/GarvitDeveloper/vision-releases/releases) page. 

Download the .DMG file and open it on your Mac. 

It might give a warning so go to **Settings > Privacy and Security** and there will be an option to open the app anyway.

For the terminal command on a Mac, run this once, then type `vision` in any folder: 

```
sudo mkdir -p /usr/local/bin && sudo ln -sf "/Applications/Vision AI.app/Contents/MacOS/vision" /usr/local/bin/vision
```

**Mac with Intel processor build coming soon**

## Install on Linux

You need a 64-bit Intel or AMD computer with a desktop. These steps have not been tried on a real
Linux computer yet. Screen control needs an X11 session, because Wayland blocks it.

Download one of these from the [Releases](https://github.com/GarvitDeveloper/vision-releases/releases) page.

**Ubuntu and Debian:** the deb package adds the app to your menu and the `vision` command.

```
sudo apt install ./vision_1.7.0_amd64.deb
```

Remove it with `sudo apt remove vision-ai`.

**Other systems:** the AppImage runs without installing. It contains only the app, not the `vision`
command. If it does not start, install FUSE 2 (`libfuse2` on Ubuntu 22.04).

```
chmod +x Vision-1.7.0-x86_64.AppImage
./Vision-1.7.0-x86_64.AppImage
```

Keys are kept in the desktop's password store, such as GNOME Keyring or KWallet, so one must be
running.

## Vision CLI

`vision` works in the current folder and shares its sign-in, tasks, projects, models and settings with
the app. Both can be open at the same time.

```
vision                          start a conversation here
vision "fix the failing test"   start with a message
vision -c                       continue the last task in this folder
vision -r 1a2b3c4d              open a task by its id
vision -p "explain this" --json print one answer for a script
git diff | vision -p "review"   read from another program
vision --mode auto --copy --verify --budget 2 "..."
vision login | logout | app | tasks | projects | models | key | config | mcp | export | doctor
```

While the agent works, new messages wait in a queue and are sent when it is done. Press up to edit
them. Esc stops the agent and gives waiting messages back. `?` lists all keys.

With `-p` nobody can approve anything, so requests are denied. Use `--mode auto` to let it work.

## Commands in a task

These work in the app and in the CLI. `/help` lists them all.

| Kind | Commands |
| --- | --- |
| Task | `/new` `/resume` `/rename` `/compact` `/context` `/cost` `/budget` `/model` `/mode` `/plan` `/verify` `/export` `/stop` |
| Code | `/init` `/diff` `/undo` `/review` `/security-review` `/test` `/commit` `/issue` `/pr` `/checks` `/copy` `/ui-test` `/record` `/ps` `/open` |
| App | `/memory` `/skills` `/mcp` `/schedules` `/settings` `/sandbox` `/playbooks` `/undo-files` `/local` `/requests` `/status` `/doctor` `/help` |

A line that starts with `!` runs a shell command with your own access. The agent sees the output.
Markdown files in `.vision/commands` or `.claude/commands`, in the project or your home folder, become
commands too. `$ARGUMENTS` in the text is replaced by what follows the command.

## First start

The installers are not signed with a paid certificate yet, so your system asks you to confirm.

- **Mac:** drag Vision AI to Applications and open it once. When macOS stops it, open System
  Settings, Privacy & Security, scroll down and choose **Open Anyway**.
- **Windows:** on the blue screen choose **More info**, then **Run anyway**.
- **Ubuntu, Debian:** `sudo apt install ./vision_<version>_amd64.deb`
- **Other Linux:** make the AppImage executable with `chmod +x`, then open it. If it does not start,
  install FUSE 2 (`libfuse2`).

The Windows and Linux versions are new and have had less testing than the Mac version. On Linux,
screen control needs an X11 session, and keys need a password store such as GNOME Keyring or KWallet.

Only download Vision AI from this page. `SHA256SUMS.txt` in each release lets you check a file.

## Set up

1. Create an account.
2. In Settings, Models, add a key from Anthropic, Google, OpenAI, OpenRouter or Groq. Or use a
   model on your own computer with Ollama or LM Studio, without a key.
3. Describe a task. The agent asks before it changes anything, until you choose another mode.

For the terminal command on a Mac, run this once, then type `vision` in any folder:

```
sudo mkdir -p /usr/local/bin && sudo ln -sf "/Applications/Vision AI.app/Contents/MacOS/vision" /usr/local/bin/vision
```

The Windows installer and the deb package set up the command for you. The AppImage contains only the
app.

## Permissions

- Ask first asks before writes, commands, desktop control, web access, connector tools and anything
  outside the workspace.
- Plan only reads. It cannot change files or run commands.
- Auto works without asking. Settings, Permissions lists what it still asks about: deleting, sending,
  changing git history, changing the system, and (off by default) changing files outside the project.
- Full access never asks.
- Locked folders are refused in every mode.

Auto mode reads the text of a command to judge it. A script that the agent runs can do anything your
user account can do, so this is a safeguard and not a sandbox.

For a real boundary, turn on the sandbox in Settings, Permissions. The macOS sandbox lets commands
write only inside the workspace and hides keys and other private folders. Docker works on every
system and shows commands nothing but the workspace. Network access is off unless you allow it.
Programs started to test your app need the desktop, so they run outside the sandbox.

Before each message the app takes a snapshot of the folder in its own data folder. "Undo everything"
and editing a message can restore it, including changes made by commands. Files that git ignores are
not covered, and neither are folders with more than 60,000 files.

Reading and pressing controls uses the system's accessibility data. macOS asks for permission under
Accessibility and Screen Recording. Windows needs no permission, but apps that run as administrator
are out of reach.

Moving the mouse to the top-left corner stops desktop control. Only the primary display is supported.

## Where data lives

| Data | Place |
| --- | --- |
| Tasks, settings, memories, schedules, attachments, audit log, screenshots | The local data folder shown in Settings |
| Model keys, GitHub token, session, connector values | Windows Credential Manager or macOS Keychain |
| Profile, project names and instructions, task titles, audit summaries | The cloud project |
| Message text and tool output | The cloud project, only if Sync message text is on |

Deleting a task removes it here and in Supabase. Copies on other devices stay until deleted there.

## Help

[Report a problem](https://github.com/GarvitDeveloper/vision-releases/issues). Reports are public, so
leave out keys and personal information.

[Privacy Policy](PRIVACY.md) and [Terms of Use](TERMS.md)

Copyright 2026 Garvit Nagpal. All rights reserved. Open source parts are under their own licenses,
listed in the app.
