# Commands

Commands are plain messages that start with the trigger prefix (`TRIGGER_PREFIX`, default `eva `).
Matching is case-insensitive. Examples below assume the default prefix.

## Triggers

A message reaches Eva when it matches one of these, checked in `parse_trigger()`:

| Trigger | Notes |
|---|---|
| Prefix: `eva what's the weather` | Can run image generation |
| Leading mention: `@Eva what's the weather` | Only a mention at the very start counts. Can run image generation |
| Reply to one of Eva's tracked messages | Continues a text conversation. Never starts image generation |
| Any message in a 1:1 DM | `standalone` mode only |
| Bot username as a prefix | `standalone` mode only |

Processing order is fixed: **sender authorization, whitelist/admin commands, reply-trigger detection,
prefix/mention parsing, reply generation.** A valid trigger never implies permission.

## Who can use what

| Role | Access |
|---|---|
| Owner | Everything |
| Admins (`ADMIN_USER_IDS`) | Chat and all admin commands, without being whitelisted |
| Whitelisted users | Chat and user-level commands |
| Everyone else | Ignored (in `assistant` mode) |

`eva dl` and `eva yuri` are available to any user who can message Eva, as noted below.

## Conversation

| Command | Who | What it does |
|---|---|---|
| `eva <anything>` | allowed users | Normal reply |
| `eva clear` | admin | Clears this channel's remembered history and cached images |
| `eva summarize [N]` / `eva tldr [N]` | allowed users | Summarizes the last N messages (up to 200) |
| `eva watermark <on\|off\|status>` | admin | Controls the trailing watermark on replies |

## Memory

| Command | What it does |
|---|---|
| `eva remember <text>` | Saves a note about you (20 notes of up to 500 characters) |
| `eva remember`, `eva memory`, `eva memories` | Lists your notes |
| `eva forget <N>` | Removes note number N |
| `eva forget all` | Removes all your notes |

Notes are injected into Eva's context for your messages only, labelled as untrusted data.

## Reminders

| Command | What it does |
|---|---|
| `eva remind ...` / `eva remindme ...` | Schedules a reminder from natural language |
| `eva reminders` | Lists your reminders |
| `eva forget reminder <id>` | Deletes a reminder |

Reminder requests inside ordinary messages are also detected by a small model call and confirmed
in the reply.

## Personas

See [Personas](Personas) for details.

| Command | Who |
|---|---|
| `eva persona create <name> <instructions>` | admin |
| `eva persona edit <name> <instructions>` | admin |
| `eva persona delete <name>` | admin |
| `eva persona channel <name>` / `eva persona channel reset` | admin |
| `eva persona list` (or `eva persona`) | allowed users |
| `eva persona show <name>` | allowed users |
| `eva persona use <name>` | allowed users, for their own prompts |
| `eva persona reset` | allowed users |

## Whitelist (assistant mode)

| Command | Who |
|---|---|
| `eva whitelist list` | allowed users |
| `eva whitelist add @user` (or an ID) | owner and admins |
| `eva whitelist remove @user` | owner and admins |
| `eva whitelist clear` | owner and admins; wipes the whole whitelist |

Admins are always effectively whitelisted and show up in the list. These commands are not available in
`standalone` mode.

## Social (admin)

| Command | What it does |
|---|---|
| `eva join <invite>` | Joins a server from an invite |
| `eva friends accept @user` / `eva friends deny @user` | Handles a friend request |
| `eva accept [@user]` / `eva deny [@user]` | Same, defaulting to the most recent request |
| `eva review [@user]` | Accepts a request and opens a named application group with you |

In an admin DM with a pending request, reply `y` (accept), `r` (accept and open a group) or `n` (deny).
Accepting an applicant from their application group removes the other participants and Eva leaves, deleting
the group. Pending requests are persisted and admins are notified again after a restart.

## Terminal (admin)

| Command | What it does |
|---|---|
| `eva shell <command>` / `eva exec <command>` | Runs a command in the sandboxed terminal |

Needs `TERMINAL_ENABLED`. See the [Security Model](Security-Model#terminal).

## Utilities

| Command | Who | What it does |
|---|---|---|
| `eva dl <url>` / `eva download <url>` | any user who can message Eva | Downloads media with `yt-dlp` and uploads it. Uses the guild upload limit, or a default in DMs. Fails if the file is too large |
| `eva yuri` | any user who can message Eva | Sends one random image from `yuri.db`. DMs and group chats may get NSFW rows (as spoilers); server channels only get rows marked SFW |

## Natural-language features

These need no command, only a normal prompt:

- **Images:** explicit requests such as "generate an image of a red fox" start image generation. Detection
  is deliberately conservative; vague requests like "make me a pfp" go to the text path.
- **Image reading:** when a model with vision is configured, attached or recent images can be inspected
  if the question needs them.
- **Tools:** web search, documentation lookup and terminal use, depending on keys and scope.
