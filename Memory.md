# Memory

Memory is a folder of plain markdown notes in `%USERPROFILE%\.vael\memory`. Vael writes the selected notes into a marked block of your global `CLAUDE.md`, so every session, in Vael or in a plain terminal, starts with them.

The notes themselves are just text with no special markup. Which of them load is decided in one file next to them, `memory.config.json`.

## memory.config.json

```json
{
  "always": ["profile/", "projects/", "todo.md"],
  "recent": [
    { "dir": "journal/days", "take": 7, "sortBy": "name", "order": "desc" },
    { "dir": "journal/months", "take": "all", "sortBy": "name", "order": "desc" }
  ],
  "never": ["archive/"],
  "tags": { "WORK": "how/work.md" }
}
```

| Key | Meaning |
|---|---|
| `always` | Files and folders that always load. A trailing slash means the whole folder |
| `recent` | Take the N newest files of a folder. With `sortBy: "name"`, date-named files (`2026-10-26.md`) sort chronologically, and editing an old note does not push out a new one, which would happen if sorting by modification time |
| `never` | Never loaded. Useful for an archive you read on demand |
| `tags` | Not loaded by default. Mention the tag in a message and the model is told which file to read |

Why load so much? A memory of a few dozen notes is tens of thousands of tokens, a few percent of a 1M window. It is usually cheaper to load it all than to build clever selection.

## The Memory page

- a list of files with sizes and how many tokens the loaded part takes
- a **graph** view: folders as constellations and files as stars. Zooming in unfolds groups
- editing, renaming and new files right in the app

Changes on disk are picked up automatically, and the `CLAUDE.md` block is rebuilt.
