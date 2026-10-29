# vael CLI

A small command-line tool that ships with Vael. It talks to the running app through files in `%USERPROFILE%\.vael`, so it works from any terminal, including from inside a Claude Code session: the model can schedule its own wake-ups or read old summaries.

On Windows it is `vael.cmd`. In Git Bash, where `.cmd` files are not resolved, call it as `node <vael>\native\cli\vael-cli.mjs`.

## Commands

```
vael wake ...        wake-ups                      (vael wake help)
vael hb ...          heartbeat on/off, session     (vael hb help)
vael tg "text"       send a Telegram message
vael summary ...     compaction summaries          (vael summary help)
vael status          what is enabled right now
```

### wake

```
vael wake 5min                  in 5 minutes
vael wake 2h --text "check"     with a text
vael wake --at 09:00            at a time
vael wake every 30min           repeating
vael wake list                  scheduled
vael wake cancel <id>
vael wake clear
```

Units: `s`, `m`/`min`, `h`, `d`. A bare number means minutes.

### hb

```
vael hb on [--session <uuid>]
vael hb off
vael hb session <uuid|this>
vael hb template "<template>"
vael hb show
```

### summary

```
vael summary <uuid|this>                 list
vael summary <uuid|this> <N|last|all>    print text
```

### `this`

Wherever a session id is expected, `this` means the session the command was run from. It is taken from the environment of the Claude Code process, or else guessed as the most recent session of the current folder.

If Vael is not running, commands are queued and applied on the next start. The CLI tells you when that happens.
