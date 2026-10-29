# Usage and Limits

## The stats line

Every answer in chat view ends with a line like:

```
13.6 s · ↑ 942 (+417k cache) · ↓ 1k
```

| Part | Meaning |
|---|---|
| `13.6 s` | How long the answer took |
| `↑ 942` | New input: your message, tool results, anything the model had not seen before |
| `(+417k cache)` | Context read back from the prompt cache |
| `↓ 1k` | Output: everything the model wrote, including thinking and tool calls |

Hover any part for an explanation.

## Why one answer can read millions of cache tokens

An answer is often not one request. Each tool call (read a file, run a command) is a separate request to the model, and **every request reads the whole context again**.

With a 400k context, an answer with 15 tool calls reads about 15 × 400k = 6M cache tokens. That is not a bug, and the 1M context window is not exceeded: the window limits each single request, not the sum over an answer.

Cache reads are cheap compared to fresh input, but at this scale they still eat into your limits. What helps:

- **Compact long sessions.** After `/compact` the context drops from hundreds of thousands to tens of thousands of tokens, and every following request becomes cheaper
- **Prefer fewer, larger steps.** Ask for a change in one go rather than many small round trips
- **Don't leave a session idle for over an hour and then continue.** The cache expires, and the next request writes the whole context to cache again, which costs more than a read

## Limits

The sidebar shows the 5-hour and 7-day windows with time until reset, and the Accounts page shows them per account. The values arrive together with model answers (`rate_limit_event`). Vael does not poll for them, because a silent `/usage` call would itself cost usage. So:

- a fresh account shows *no data* until its first answer
- after a long pause the numbers are as old as the last answer

## Statistics

The Statistics page counts tokens from your session files: daily chart, activity by hour, models, top sessions, a 26-week heatmap and streaks. The first count reads every session and takes a second or two. After that only new lines are read.
