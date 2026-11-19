# Configuration

Settings come from environment variables, loaded from a `.env` file (see
`uv run eva --show-env-path` for the search paths). Values are validated at startup; out-of-range
values are rejected with an error.

## Account modes

Set with `ACCOUNT_MODE` or `uv run eva settings set account-mode <mode>`.

| Mode | Behavior |
|---|---|
| `assistant` | Selfbot-style. Runs on the owner's account. Only the owner, admins and whitelisted users are served. No planned follow-up splitting. |
| `standalone` | Bot-account style. Replies to every non-empty message in 1:1 DMs. In servers and group chats it needs the prefix, the bot's username, a mention, or a tracked reply. Long replies can be split into delayed follow-ups. |

## Core

| Variable | Purpose |
|---|---|
| `DISCORD_TOKEN` | Discord account token |
| `API_KEY`, `API_BASE_URL` | Chat completions provider (default base URL `https://api.deepseek.com`) |
| `MODEL_NAME` | Text and tool model (default `deepseek-v4-flash`) |
| `SPLIT_MODEL_NAME` | Model for follow-up splitting; empty means `MODEL_NAME` |
| `TOS_MODEL_NAME` | Model for moderation; empty means `MODEL_NAME` |
| `TRIGGER_PREFIX` | Prefix that addresses Eva. Quote it to keep the trailing space: `"eva "` |
| `ACCOUNT_MODE` | `assistant` or `standalone` |
| `RESPONSE_CONTEXT_MESSAGES` | Recent channel messages pulled for context (1 to 100) |
| `FOLLOWUP_DELAY_MIN_SECONDS`, `FOLLOWUP_DELAY_MAX_SECONDS` | Delay window for split follow-ups (0 to 10) |
| `STATE_DIR` | Directory for persistent state (default `.`) |

## Access and rate limiting

| Variable | Purpose |
|---|---|
| `ADMIN_USER_IDS` | Comma-separated Discord IDs treated as admins; they bypass the whitelist for chat |
| `RATE_LIMIT_MAX_REQUESTS` | Requests per window per user (1 to 10000, default 20); admins are exempt |
| `RATE_LIMIT_WINDOW_SECONDS` | Window length (1 to 3600) |

## Images

| Variable | Purpose |
|---|---|
| `IMAGE_API_KEY`, `IMAGE_API_BASE_URL` | Image generation service (`/images` endpoint) |
| `IMAGE_MODEL_NAME`, `IMAGE_LANGUAGE`, `IMAGE_INCOGNITO` | Image request options |

To let Eva read Discord image attachments, use a vision-capable model (for example
`deepseek-v4-flash-vision-exp`). See [Architecture](Architecture#vision) for how that works.

## Tools

| Variable | Purpose |
|---|---|
| `CONTEXT7_API_KEY` | Enables documentation lookup |
| `EXA_API_KEY` | Enables web search |
| `PLAYWRIGHT_ENABLED`, `PLAYWRIGHT_TIMEOUT_SECONDS`, `PLAYWRIGHT_MAX_CONTENT_CHARS` | Browser page fetching |
| `AUTONOMOUS_TOOL_SCOPE` | Who may trigger autonomous tool calls: `disabled`, `owner_admin`, `whitelisted`, `any` |
| `MAX_AUTONOMOUS_TOOL_CALLS`, `MAX_AUTONOMOUS_TOOL_CONCURRENCY`, `MAX_AUTONOMOUS_TOOL_ROUNDS` | Tool loop limits |

## Terminal

| Variable | Purpose |
|---|---|
| `TERMINAL_ENABLED` | Enables `eva shell` / `eva exec` and the terminal tool |
| `TERMINAL_AUTONOMOUS_ENABLED` | Lets normal replies call the terminal tool |
| `TERMINAL_WORKDIR` | Working directory (default `/tmp/eva-terminal`) |
| `TERMINAL_SHELL`, `TERMINAL_TIMEOUT_SECONDS`, `TERMINAL_MAX_OUTPUT_CHARS` | Runner limits |
| `TERMINAL_COMMAND_MODE` | `allowlist` by default |
| `TERMINAL_NETWORK_ENABLED` | `false` by default |

## Safety and networking

| Variable | Purpose |
|---|---|
| `TOS_FAILURE_MODE` | `fail_closed` or `fail_open` when the moderation call itself fails |
| `ALLOW_PRIVATE_OUTBOUND` | Allow requests to private addresses (default `false`) |
| `OUTBOUND_ALLOWED_HOSTS` | Optional exact-hostname allowlist for every outbound request |
| `MAX_HTTP_RESPONSE_BYTES` | Cap on HTTP response bodies |
| `NOPECHA_ENABLED`, `NOPECHA_API_KEY` | CAPTCHA solving. On by default; challenge data is sent to NopeCHA. An empty key uses keyless solving |
| `INTERACTION_LOG_ENABLED`, `INTERACTION_LOG_PATH` | Optional interaction log |

## State files

All live under `STATE_DIR`. Paths are validated (no symlinks, safe permissions), and JSON stores
are written atomically via a temp file and `os.replace`.

| File | Store | Contents |
|---|---|---|
| `whitelist.db` | SQLite | Whitelisted user IDs. A legacy `whitelist.json` is imported once and renamed `.bak` |
| `user_memory.json` | JSON | Per-user remembered notes |
| `reminders.json` | JSON | Scheduled reminders |
| `personas.json` | JSON | Persona library and activations ([format](Personas#storage-format)) |
| `tracked_messages.json` | JSON | IDs of Eva's messages, used for reply chaining |
| pending friend requests | JSON | Requests awaiting admin review, kept across restarts |
| `yuri.db` | SQLite | Optional local image database for `eva yuri`; not in version control |

Channel history and the vision image cache are in-memory only and are lost on restart.
Image bytes are never written to `STATE_DIR`.

With docker-compose, a named volume is mounted at `/app/state` so state survives rebuilds.
