# Development

The repo's `AGENTS.md` is the authoritative guide. This page is a summary.

## Setup and commands

```bash
uv sync --group dev
uv run eva         # run
uv run lint        # ruff
uv run tests       # packaged test command
uv run pytest -q   # targeted runs
uv run pyright     # type gate
uv run build       # Nuitka build
```

A change is ready when `uv run lint`, `uv run pytest -q` and `uv run pyright` all pass. `ruff` and
`pyright` complement each other; neither replaces the other. If a command name changes in `pyproject.toml`,
update the README, `AGENTS.md` and CI in the same change.

## Style

- Small functions with one job; early returns over nesting.
- Explicit names that say what layer they belong to (`parse_trigger`, `deliver_owner_response`).
- Thin orchestration, thick domain helpers.
- Normalize data once at boundaries (API JSON to a typed object, trigger text to `TriggerDecision`).
- Shared small limits go in `constants.py`; env-driven values go in `config.py`; big prompt bodies and
  one-off regexes stay local.
- Comments explain non-obvious intent only.

## Where new code goes

| Change | Put it in |
|---|---|
| New trigger syntax | `parse_trigger()` plus tests in `tests/unit/test_triggering.py` |
| New command | A `*_commands.py` module returning `CommandOutcome`, one dispatch block in `handlers._dispatch_commands` |
| Whitelist or admin rules | `discord/commands.py` and `tests/unit/test_whitelist_commands.py` |
| Prompt wording | `prompts/*`, composed only in `prompts/builder.py` |
| A new persistent store | `state/`, using `write_text_atomic`, with a rollback-on-failed-save test |
| Image behavior | `images/*`, with client, service and detector tests |

## Rules worth remembering

- Keep `app.py`, `discord/client.py` and `cli.py` thin.
- Do not reorder the handler flow: authorization comes before commands, commands before triggers.
- Persist history and tracked IDs only after the primary response was delivered.
- Tracked replies must not start image generation.
- Parse YES/NO model output strictly via `ai/parsing.py`; never use substring checks.
- Route every new reply path through `_finalize_reply()` so it gets moderation, code extraction and
  exactly one watermark. Never store watermarked text in model-facing state.
- Do not hide behavior in prompt wording when Python should enforce it.

## Testing

Tests are unit-first, with small fakes instead of real Discord or network calls. For any new branch add a
positive case, a negative case, a malformed or empty input case, and a failure-path case when AI or
network behavior is involved. Test helpers directly (`parse_trigger`, `handle_whitelist_command`,
`deliver_owner_response`) rather than building large Discord mocks.

Example files to copy from:

| Kind | File |
|---|---|
| Store | `tests/unit/test_reminder_store.py`, `tests/unit/test_persona_store.py` |
| Command | `tests/unit/test_memory_commands.py`, `tests/unit/test_persona_commands.py` |
| Prompt | `tests/unit/test_prompts.py` |
| Reply flow | `tests/unit/test_reply_generation.py` |

## Adding a command, step by step

1. Create `discord/<name>_commands.py` with `handle_<name>_command(...) -> CommandOutcome` and a private
   parser that returns `None` when the message is not yours.
2. Call it from `_dispatch_commands` in `handlers.py` and pass the result to `_handle_command_outcome`.
3. If it needs state, add a store under `state/`, export it from `state/__init__.py` and construct it in
   `app.py`.
4. Add tests for the parser, each permission branch and the failure path.
5. Document it on the [Commands](Commands) wiki page and in the README.
