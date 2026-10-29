# Terminal and Chat

Every session can be shown in two ways. The switch is in the header (*Терминал / Чат*).

## Terminal

The genuine Claude Code TUI running in a pseudo-terminal. It is exactly what you get in a console window, including every slash command, the permission prompts and the CLI's own rendering.

Use it when you need something the chat view does not show yet, or when you simply prefer the CLI.

## Chat

The same session as a chat. Under the hood Vael runs `claude` in stream-json mode and renders the events itself:

- text streams in as it is generated, and your message appears instantly and pulses until the model picks it up
- tool calls fold into one line per answer (`21 steps · Bash ×12, Read ×5`) and expand on click
- `Edit` and `Write` are shown as diffs with `+N −M`
- every answer ends with a stats line, see [Usage and Limits](Usage-and-Limits)
- model, effort and permission mode are set next to the composer
- `/compact` becomes a card, see [Compaction and Summaries](Compaction-and-Summaries)

Most slash commands work in chat mode: `/compact`, `/clear`, `/context`, `/model`, `/effort`. Interactive ones such as `/rewind` or `/plan` need the terminal.

## Same session, same history

Both views write to the same session file, so you can switch at any time and nothing is lost. One session runs one process at a time: switching view restarts the process in the other mode.

Switching view can make the next answer more expensive: the prompt cache from the old process is often not reused, and the whole context is written to cache again. With a big context, avoid flipping back and forth for no reason.

## Links

Links in answers open in your default browser. Only `http`, `https` and `mailto` links are opened, nothing else.
