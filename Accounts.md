# Accounts

Vael can hold several Claude logins at once and switch between them, for example a personal and a work subscription.

## How it works

Every account is a separate Claude Code config folder in `%USERPROFILE%\.claude-accounts\<name>`, and Vael starts `claude` with `CLAUDE_CONFIG_DIR` pointing at it. Logins, plans and limits are therefore fully separate.

Sessions are **not** stored per account. Each account's `projects` folder is a link to the shared store `%USERPROFILE%\.vael\sessions`, so:

- every account sees the same session list
- you can continue a session started on one account with another one
- deleting or logging out of an account never deletes sessions

## The Accounts page

Each account has a card with:

- plan (Pro, Max) and how long the login stays valid
- live tiles for the 5-hour and 7-day limits
- buttons to switch, log out and delete

**Add account** asks for a name and opens a login terminal, just like on first launch.

## Switching

Switching is blocked while a session is running. A running `claude` process belongs to the account it was started with, so stop running sessions first.

## Logging out and deleting

- **Log out** (*Выйти*) removes only the login. The account stays in the list, and you can log in again later
- **Delete** (*Удалить*) removes the account folder. Sessions stay because they live in the shared store. Personal settings of that account folder, such as its `settings.json`, are deleted

If you log out of **every** account, Vael shows the *Log in again* (*Войдите снова*) screen with your accounts and a login button for each.

Deleting the **last** account is allowed. The confirmation warns you, and afterwards Vael returns to the first-launch screen.

## Limits in the sidebar

The sidebar shows `5h · 50% (4h 30m)` and `7d · 18% (3d 5h)`: usage and time until reset. The numbers come with model answers, so they appear after the first answer on a fresh account and may lag a little behind reality. See [Usage and Limits](Usage-and-Limits).
