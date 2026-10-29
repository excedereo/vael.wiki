# Architecture

For contributors. Vael is Electron + React + TypeScript built with Vite.

## Processes

```
main (Electron, Node)
├── AccountManager        accounts, config folders, login state
├── ipc/pty.ts            Terminal view: claude in node-pty, output → xterm.js
├── services/ChatService  Chat view: claude -p --input-format/--output-format stream-json
├── services/ChatHistory  session jsonl → chat items (the same shape the live stream builds)
├── services/StatsService incremental token statistics over all jsonl files
├── services/MemoryService memory notes → block in the global CLAUDE.md
├── services/ClaudeBin    the only place that locates the claude executable
└── modules/heartbeat     scheduled messages

renderer (React)
├── App.tsx               startup phases: deps → accounts → main UI
├── context/SessionContext running PTY sessions, status, spawn/kill
├── hooks/useChatSession  stream-json events → chat items, outbox, compaction
└── components/           ChatView, Sidebar, AccountsPage, MemoryPage, …
```

## Startup phases

1. **Dependencies.** Is `claude` installed? If not, show `DepsScreen`
2. **Accounts.** None at all → first launch. All logged out → *Log in again*
3. **Main UI**

## Sessions

All sessions live in `%USERPROFILE%\.vael\sessions`. Every account's `projects` folder is a link to that store, so every account sees one list. A session is a Claude Code `jsonl` file and an optional `<id>.meta.json` with Vael's own data: title, archive flag, tags.

## Two ways to run claude

- **Terminal**: `claude --resume <id>` in a PTY. Status (thinking, waiting, idle) comes from watching the jsonl and the CLI's `sessions/<pid>.json`
- **Chat**: one long-lived `claude -p` per session in stream-json mode with `--include-partial-messages` and `--replay-user-messages`. Control requests: `initialize`, `set_model`, `set_permission_mode`, `interrupt`, `get_context_usage`

Things the stream does not carry, such as the compaction summary and restored files, are read from the jsonl right after the event.

## Rules worth knowing

- Locate `claude` only through `services/ClaudeBin.ts`. It is resolved again until found, so installing Claude Code while Vael runs needs no restart
- Stop a PTY only through `SessionContext.kill(sessionId)`. Calling the IPC directly skips cleanup
- Don't switch accounts while PTYs are alive
- Business logic lives in hooks, not in components

## Build

```bash
npm install
npm run dev      # hot reload
npm run build    # main + renderer
```

Type checks: `npx tsc --noEmit -p tsconfig.app.json` and `-p tsconfig.electron.json`. Plain `-p .` checks nothing.
