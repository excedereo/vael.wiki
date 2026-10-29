# Heartbeat

Heartbeat sends a message into a running session on a schedule. Use it for reminders, periodic checks, or to let the model do something on its own every so often.

## Modes

- **Once, after an interval**: in 30 minutes
- **Once, at a time**: at 09:00
- **Repeating**: every 2 hours

## Template

The message is built from a template with placeholders:

| Placeholder | Becomes |
|---|---|
| `<time>` | current time |
| `<date>` | current date |
| `<timefromlastmessage>` | how long ago the last message in the session was |
| `<text>` | the text given to this particular wake-up |
| `<text?, >` | the text with a prefix, only if text is given |

## Behaviour

- The queue lives in `%USERPROFILE%\.vael\heartbeat-queue.json` and survives restarts
- If the session is busy, sending waits up to 5 minutes and is then forced
- Heartbeat needs a **running** session process. It checks that the process is alive, not just that the session looks idle
- Repeating tasks keep their schedule: the next run is counted from the planned time, not from when the message was actually delivered

## From a terminal

```
vael wake 30min
vael wake 2h --text "check the build"
vael wake --at 09:00
vael wake every 30min
vael wake list | cancel <id> | clear

vael hb on --session <uuid>
vael hb off
vael hb template "<time> <text?, >"
```

See [vael CLI](Vael-CLI).
