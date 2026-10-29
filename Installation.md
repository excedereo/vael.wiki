# Installation

## 1. Run the installer

Download `Vael-Setup-x.y.z.exe` from [Releases](https://github.com/excedereo/vael/releases/latest) and run it.

**SmartScreen or Defender warns about the file.** The installer is not code-signed yet, and a new unsigned file has no reputation with Microsoft, so Windows shows a warning. Click *More info → Run anyway*. If you want to be sure, upload the file to [VirusTotal](https://www.virustotal.com) first. Past releases came back clean.

## 1½. Language

The very first screen asks for the interface language, English or Russian. You can change it later in *Settings → Interface*. Switching reloads the window, and running sessions keep going.

## 2. Claude Code

Vael runs the real `claude` CLI, so it has to be installed. On start Vael checks for it **before anything else**, because without it even logging in will not work.

If it is missing, you get the *Claude Code is required* (*Нужен Claude Code*) screen:

- **Install automatically** runs the official installer (`irm https://claude.ai/install.ps1 | iex`). It takes a minute or two and may take up to five on a slow connection
- **Check again** is for when you installed it yourself in the meantime
- **How to install manually** opens the official setup guide

After an automatic install you do **not** need to restart Vael. The official installer puts `claude.exe` into `%USERPROFILE%\.local\bin` and Vael looks there directly.

**npm** appears on that screen for information only. You do not need it for the normal install. It is used only when you pick a specific Claude Code version in settings.

## 3. First account

Give the account a name. It is only for you, e.g. `main` or `work`. The name becomes a folder name, so it is limited to Latin letters, digits and `. _ - @`. Cyrillic is transliterated as you type (`основной` → `osnovnoy`).

Vael then opens a terminal window with `claude auth login`. Log in in your browser as usual. Vael notices the login on its own and continues.

You need a Claude Pro or Max subscription: Vael logs in with your claude.ai account.

## Where things live

| Path | What |
|---|---|
| `%USERPROFILE%\.claude-accounts\<name>` | Per-account Claude Code config (`CLAUDE_CONFIG_DIR`) |
| `%USERPROFILE%\.vael\sessions` | All session history, shared by every account |
| `%USERPROFILE%\.vael\memory` | Memory notes, see [Memory](Memory) |
| `%USERPROFILE%\.vael\logs` | Logs, useful for bug reports |

## Updating

Vael checks for new releases and offers to update. Your sessions, accounts and settings stay where they are.
