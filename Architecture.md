# Architecture

The code is split by responsibility. Each layer has one job, and the composition root only wires.

## Module map

| Path | Responsibility |
|---|---|
| `src/main.py`, `src/eva/cli.py` | Entry points; `cli.py` is a thin wrapper for lint/tests/build |
| `src/eva/app.py` | Composition root: constructs clients, stores and services, starts and stops them. No behavior |
| `src/eva/config.py` | Environment loading, validation, `Settings` |
| `src/eva/constants.py` | Shared limits, marks and tuning knobs |
| `src/eva/discord/` | Everything Discord-facing (below) |
| `src/eva/ai/` | Transport, orchestration, response shaping, moderation, tool handling |
| `src/eva/images/` | Image-intent detection, `/images` transport and validation, asset download |
| `src/eva/prompts/` | Prompt text and composition only |
| `src/eva/state/` | Small persistence and in-memory stores |
| `src/eva/tools/` | Web search, docs lookup, browser, vision tools and their authorization |
| `src/eva/terminal/`, `downloads/`, `reminders/`, `yuri/`, `captcha/`, `security/` | Feature services |

### `discord/`

| File | Role |
|---|---|
| `client.py` | Creates the client, registers events, hands messages to the handler. Nothing else |
| `handlers.py` | Orchestration facade: authorization, command dispatch, triggers, context, reply, persistence |
| `triggers.py` | `parse_trigger()` is the single source of truth for trigger syntax |
| `commands.py` | Whitelist parsing and admin checks |
| `*_commands.py` | One module per command family (memory, reminders, personas, terminal, social, ...) |
| `context.py` | Read side: channel history and reply-context fetches |
| `delivery.py` | Write side: send, edit, reply |
| `formatting.py` | Chunking and loading text |
| `code_attachments.py` | Turns fenced code blocks into file attachments |

Read and write stay separate: fetching context never lives next to sending messages.

## Message flow

```
Discord event
  -> client.py            (hand off)
  -> handlers.on_message
       1. sender authorization (owner / admin / whitelist)
       2. command dispatch   (each *_commands.py returns a CommandOutcome)
       3. reply-trigger detection (TrackedMessageStore)
       4. prefix / mention parsing (parse_trigger)
       5. rate limit, requester context (incl. user memory)
       6. ReplyGenerationService.generate_reply
       7. delivery
       8. persist history and tracked IDs, only if delivery succeeded
```

Command modules return a `CommandOutcome` (handled flag, content, attachments), and the handler delivers
it. A command that matches never falls through to the AI path.

## Reply generation

`ai/orchestrator.py` owns the sequence for one reply:

1. Reminder detection: a confirmation short-circuits normal chat.
2. Image detection: if the user explicitly asked for an image and the trigger allows it, run image generation.
3. Otherwise build the system prompt and call the model with context, history and tools.
4. Finalize: moderation check, code-block extraction, and exactly one watermark.

Every AI-derived reply, including reminder confirmations, goes through the same finalization.

### System prompt

`prompts/builder.py` is the only place the prompt is assembled, in this order, joined by `---`:

1. persona (`persona.py`)
2. custom persona, when one resolves (`custom_persona.py`)
3. capabilities (what tools exist right now)
4. environment
5. formatting
6. runtime context (channel, identity rules)
7. security

### Tool loop

The model can call tools (search, docs, terminal, image inspection) across several rounds, bounded by
`MAX_AUTONOMOUS_TOOL_*`. When reasoning is on, the provider's `reasoning_content` is private and returned
unchanged across rounds.

## Moderation

- A deterministic local check rejects first-person underage claims before any model call, so it works
  even if the moderation model is unreachable.
- The moderation model (`TOS_MODEL_NAME`) answers YES or NO. Output is parsed strictly in `ai/parsing.py`:
  anything ambiguous becomes `None` and is handled explicitly.
- If the moderation call itself fails, `TOS_FAILURE_MODE` decides between fail-open and fail-closed.
- The moderation call has a generous token budget because reasoning models spend it on thinking.

## Images

Image generation is a separate mode from chat.

| Piece | Job |
|---|---|
| `images/detector.py` | Conservative yes/no: did the user explicitly ask for an image? |
| `images/service.py` | Builds the generation prompt and downloads assets |
| `images/client.py` | HTTP plus validation of the response |
| orchestrator | Shapes the Discord-visible reply |

The `/images` service is not trusted blindly: an HTTP 200 or `image_generation: true` can still carry
search-style results. The client rejects arrays that do not look generated. The description comes from
`answer` (the `images[0].prompt` field is often null). `download_url` is optional, so the code uses
`download_url or url`. If a download fails, URL-only results are used and embeds are allowed so Discord can
render them.

## Vision

The first model request is text-only. When a current, replied-to or recent cached image exists, Eva exposes
an `inspect_attached_images` tool; only if the model calls it does a separate vision request send image
bytes. Bytes are held in bounded, channel-scoped memory, cleared by `eva clear`, and never written to disk
or history. Supported: JPEG, PNG, GIF, WebP; at most four per message.

## State

Stores are deliberately boring: load, mutate, save atomically, roll back if the save fails. User-visible
validation errors (`...Error`) are separate from persistence failures (`...PersistenceError`). See
[Configuration](Configuration#state-files) for the file list.

Reply chaining depends on `TrackedMessageStore`; it is capped (256 IDs).

## Typing conventions

- Service boundaries take `Protocol`s, not concrete classes, so fakes stay simple.
- Read-only collections are `Sequence[...]`.
- `ChatMessage` lists are annotated explicitly.
- Transport clients do HTTP and normalization only; routing and policy live in orchestration.
