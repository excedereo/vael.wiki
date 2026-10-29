# Compaction and Summaries

## What `/compact` does

When a session gets long, Claude Code can replace the conversation with a **summary** written by the model. From then on the model no longer sees the old messages, only the summary plus a few files it re-reads. The context shrinks, often by more than 90%.

The CLI does this automatically when the context is nearly full, and you can trigger it yourself with `/compact`.

## The compaction card

In chat view a compaction appears as a card:

- **While running**: a moving highlight and a timer. There is no percentage, because compaction is one request and the length of the summary is not known in advance
- **When done**: the bar shrinks from *before* to *after*, e.g. `439k → 17k · −96%`, and a divider marks *above: before compaction*
- **Came back into context** (*Вернулось в контекст*) lists files the CLI restored. *N lines* means the file is in context in full, *name only* means the model knows it existed but has to read it again
- **Summary** (*Пересказ*) expands the full text the model now remembers
- **On failure** the card says why, e.g. not enough messages to compact

Compactions from history show the same card, without the animation.

## All summaries of a session

Right-click a session in the sidebar → **Summaries** (*Пересказы*). You get every compaction of that session with date and *before → after*. The latest one is expanded, and each one has a copy button.

From a terminal:

```
vael summary this            # list summaries of the current session
vael summary <uuid> last     # print the latest one
vael summary <uuid> 2        # print number 2
vael summary <uuid> all      # print all of them
```

A session id can be shortened to its first characters. See [vael CLI](Vael-CLI).

## Limitation

Summaries are read from the session file. If a session was continued with `--resume` into a **new** file, its earlier summaries stay in the old one.
