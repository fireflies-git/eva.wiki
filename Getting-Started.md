# Getting Started

## Requirements

- Python 3.12 or newer
- [`uv`](https://docs.astral.sh/uv/) for dependency management
- A Discord account token for the account Eva will run on
- An API key for an OpenAI-compatible chat completions provider (DeepSeek by default)

Optional: Playwright browsers if you enable browser tools (`PLAYWRIGHT_ENABLED`). `yt-dlp` is installed as a dependency for `eva dl`.

## Install

```bash
uv sync --group dev
```

## Configure

Copy `.env.example` to `.env` and set at least:

```env
DISCORD_TOKEN=...
API_KEY=...
API_BASE_URL=https://api.deepseek.com
MODEL_NAME=deepseek-v4-flash
```

Helpers for finding and creating the env file:

```bash
uv run eva --setup-env
uv run eva --show-env-path
```

See [Configuration](Configuration) for every variable.

> **Admin IDs:** `ADMIN_USER_IDS` is a comma-separated list of Discord user IDs with admin rights.
> Replace the value shipped in `.env.example` with your own IDs.

## Run

```bash
uv run eva                       # start the bot
uv run eva --show-logs --lines 120
uv run eva --tray                # Windows only
```

## Smoke-check the model provider

Runs without connecting to Discord. It validates text, tools, reasoning parsing, image data and file
data:

```bash
uv run eva model-check
```

## Inspect or change runtime settings

```bash
uv run eva settings show
uv run eva settings set account-mode standalone
```

## Your first message

With the default `TRIGGER_PREFIX="eva "`, send `eva hello` in a DM or channel Eva can read. In
`assistant` mode only the account owner, admins and whitelisted users get replies. See
[Commands](Commands#triggers) for every way to address Eva.

## Other entry points

```bash
uv run lint     # ruff
uv run tests    # packaged test command
uv run pyright  # type checking
uv run build    # Nuitka build
```
