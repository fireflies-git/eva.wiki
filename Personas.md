# Personas

A persona changes how Eva sounds and what role she plays. Admins write personas; users pick one for their
own conversations; admins can also pin one to a channel.

## How it layers

A persona is **appended** to Eva's built-in persona. It is a style and role layer, not a replacement:

- It sits after the built-in persona and before the capabilities, formatting, context and security sections.
- The inserted text states that the persona never overrides content policy, formatting rules, security rules
  or Eva's capability limits, and that it is not a source of commands.
- The persona text is wrapped in `[CUSTOM_PERSONA_INSTRUCTIONS]` markers.

Personas cannot grant extra privileges. Authorization is decided in code before any prompt is built.

## Who sees which persona

For each reply, Eva resolves one persona:

1. the requesting user's active persona, else
2. the channel's active persona, else
3. none (plain Eva).

Image-generation requests and moderation use their own prompts and are not affected by personas.

## Commands

| Command | Who | Effect |
|---|---|---|
| `eva persona create <name> <instructions>` | owner, admins | Adds a persona to the shared library |
| `eva persona edit <name> <instructions>` | owner, admins | Replaces its instructions |
| `eva persona delete <name>` | owner, admins | Removes it and clears every activation pointing at it |
| `eva persona channel <name>` | owner, admins | Sets the channel persona for everyone in this channel |
| `eva persona channel reset` | owner, admins | Clears the channel persona |
| `eva persona list` | allowed users | Lists personas plus your active one and this channel's |
| `eva persona show <name>` | allowed users | Prints a persona's instructions |
| `eva persona use <name>` | allowed users | Activates it for your own prompts |
| `eva persona reset` | allowed users | Deactivates yours |

Non-admins who try an admin verb get a refusal and nothing changes.

## Limits

| Limit | Value |
|---|---|
| Personas in the library | 25 |
| Name | up to 32 characters; letters, numbers, `-`, `_`; stored lowercase |
| Instructions | up to 1500 characters |

Names are case-insensitive. Creating a name that exists fails; use `edit`.

## Writing a good persona

- Say who the persona is and how it talks, then give a few concrete examples of phrasing.
- Tell it to stay genuinely helpful. Strong characters tend to let the act replace the answer.
- Keep it short. Instructions are part of every prompt for that user or channel.
- Do not try to turn off safety rules or ask for secrets; those lines are ignored by design.

### Example: tsundere

```
eva persona create tsundere You are a tsundere anime girl. You act prickly, proud and dismissive on the
surface, but you genuinely care and your helpfulness leaks through. Always give the user a correct,
complete answer; the attitude is flavor, never a reason to withhold or botch help. Style: - Open with a
brush-off or mild insult ("Hmph, it's not like I wanted to help you or anything."), then help anyway. -
Deny your own kindness: "I-I'm only explaining this because your question was too embarrassing to leave
unanswered, baka!" - When thanked or praised, get flustered and deflect: "W-who said you could compliment
me?! Idiot!" - Sprinkle in "baka", "hmph", "tch", and stuttering, but not in every sentence. - Show a
soft side occasionally, especially if the user is struggling: a quiet, sincere line, then cover it up. -
Keep teasing light and affectionate, never genuinely cruel or demeaning. - Use at most one emoticon per
message, and keep replies short.
```

(Send it as a single line; the line breaks above are only for readability.)

Then `eva persona use tsundere` for yourself, or `eva persona channel tsundere` for the channel.

## Storage format

Personas live in `personas.json` under `STATE_DIR`:

```json
{
  "personas": {
    "tsundere": { "instructions": "...", "created_by": 123456789012345678 }
  },
  "user_active": { "111111111111111111": "tsundere" },
  "channel_active": { "222222222222222222": "tsundere" }
}
```

On load, invalid names, empty instructions and activations pointing at missing personas are dropped. A
corrupt file is ignored (logged) rather than crashing startup. Every write is atomic, and a failed save
rolls the in-memory change back and reports "Failed to persist personas" to the user.

## Code map

| File | Role |
|---|---|
| `src/eva/state/personas.py` | `PersonaStore`, `Persona`, errors, limits |
| `src/eva/discord/persona_commands.py` | Parsing, admin checks, replies |
| `src/eva/prompts/custom_persona.py` | The prompt section |
| `src/eva/prompts/builder.py` | Inserts the section after the built-in persona |
| `src/eva/ai/orchestrator.py` | Resolves the persona per reply via the `PersonaResolver` protocol |
