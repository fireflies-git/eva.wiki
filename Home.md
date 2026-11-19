# Eva

Eva is an AI assistant that runs on a Discord account (a "selfbot"). It answers when it is addressed,
keeps short per-channel history, can use tools (web search, documentation lookup, a locked-down
terminal, image inspection), generate images, set reminders, remember facts about people, and take on
custom personas.

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, first run, the `.env` file, the smoke check |
| [Configuration](Configuration) | Every environment variable, account modes, state files |
| [Commands](Commands) | Every `eva ...` command and who may use it |
| [Personas](Personas) | Creating, activating and writing custom personas |
| [Architecture](Architecture) | Module layout, message flow, AI and image routing |
| [Security Model](Security-Model) | Authorization, moderation, terminal and outbound limits |
| [Development](Development) | Quality gates, test conventions, where new code goes |

## Quick start

```bash
uv sync --group dev
cp .env.example .env     # then fill in DISCORD_TOKEN and API_KEY
uv run eva
```

Then message Eva with the trigger prefix, for example `eva hello`.

> The wiki documents the code as of the `main` branch. The repo's `AGENTS.md` is the authoritative
> contributor guide; the [Development](Development) page summarizes it.
