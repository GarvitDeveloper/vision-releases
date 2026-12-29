# Vision AI

A desktop agent that works on your files, runs commands and controls your screen, with the AI model
you choose. It comes with Vision CLI for the terminal.

**[Download the latest version](https://github.com/GarvitDeveloper/vision-releases/releases/latest)**

| System | File |
| --- | --- |
| Mac with Apple silicon (M1 or newer) | `Vision-<version>-arm64.dmg` |
| Mac with an Intel processor | `Vision-<version>-x64.dmg` |
| Windows 10 or 11 | `Vision-<version>-x64-setup.exe` |
| Debian, Ubuntu | `vision_<version>_amd64.deb` |
| Other Linux | `Vision-<version>-x86_64.AppImage` |

Everything the app needs is inside. You do not need Python or any other program.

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

## Help

[Report a problem](https://github.com/GarvitDeveloper/vision-releases/issues). Reports are public, so
leave out keys and personal information.

[Privacy Policy](PRIVACY.md) and [Terms of Use](TERMS.md)

Copyright 2026 Garvit Nagpal. All rights reserved. Open source parts are under their own licenses,
listed in the app.
