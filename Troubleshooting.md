# Troubleshooting

## Install and start

**Windows warns that the installer may be unsafe.**
The installer is not code-signed yet. Choose *More info → Run anyway*. See [Installation](Installation).

**"Claude Code not found" right after installing it.**
Click *Check again*. Vael looks in `%USERPROFILE%\.local\bin`, where the official installer puts it. If you installed it some other way, make sure `claude --version` works in a new terminal window.

**The window is blank or Vael does not open after a crash.**
A leftover background process may still hold the app. Close every `Vael.exe` in Task Manager and start again.

## Accounts

**"EPERM: operation not permitted, mkdir …" when re-creating an account.**
You deleted an account and immediately created one with the same name, while a running `claude` process still had the old folder open. Windows does not finish removing a folder while something uses it, and until then a new folder with that name cannot be created. Close running sessions or restart, then try again. Or use a different name.

**Logged out and limits show "no data".**
Limits arrive with model answers. Send one message on that account.

**An account name came out as `______`.**
Older versions accepted Cyrillic names, which turned into underscores in the folder name. New versions transliterate them. Create the account again with a Latin name.

## Sessions

**A session is missing from the list.**
Check the archive filter in the sidebar. Deleted sessions are in the Windows Recycle Bin and can be restored from there.

**"No conversation found with session ID" from a script or bot.**
Your script starts `claude` without `CLAUDE_CONFIG_DIR`. Set it to the account folder, e.g. `%USERPROFILE%\.claude-accounts\main`.

**Answers suddenly cost a lot.**
See [Usage and Limits](Usage-and-Limits): long context × many tool calls, an expired cache after a long pause, or switching between Terminal and Chat.

## Claude Code version

Vael reads both the CLI's terminal output and its stream-json events, and a new CLI version can occasionally change either. If something broke right after a Claude Code update, install the previous version from *Settings*, or run:

```
npm install -g @anthropic-ai/claude-code@<version>
```

## Reporting a bug

Open an [issue](https://github.com/excedereo/vael/issues) with what you did, what happened, and the relevant part of `%USERPROFILE%\.vael\logs`. Remove anything private from the logs first.
