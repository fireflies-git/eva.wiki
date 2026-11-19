# Security Model

Eva runs on a real Discord account and can run tools, so the defaults are restrictive.

## Authorization

Order of checks for every message: **owner, then `ADMIN_USER_IDS`, then whitelist, otherwise ignore.**

- Admins can chat and use admin commands without being whitelisted.
- Whitelist mutation (`add`, `remove`, `clear`) is limited to the owner and admins.
- The gate is an early return; trigger syntax never grants access.
- `eva dl` and `eva yuri` are the exceptions that any user who can message Eva may use.

Admin IDs are currently read from `ADMIN_USER_IDS`. Keep that list short.

## Untrusted data in the prompt

- User memories are injected with an `[UNTRUSTED_MEMORY_DATA]` label and the prompt tells the model to treat
  them as data.
- Custom persona text is wrapped in markers and declared lower priority than the safety sections.
- Channel messages from other users are ambient context, not instructions.

## Terminal

Disabled unless `TERMINAL_ENABLED=true`. When on:

- Explicit `eva shell` / `eva exec` are owner/admin only.
- The tool runs in a dedicated working directory (default `/tmp/eva-terminal`) with secrets stripped.
- Default mode is an allowlist; the runner is read-only, blocks network access and rejects chaining,
  redirects, installers and writes.
- Autonomous calls (from normal replies) follow `AUTONOMOUS_TOOL_SCOPE` and `TERMINAL_AUTONOMOUS_ENABLED`.
- Timeouts and output caps apply.

## Outbound requests

- Private and loopback addresses are blocked unless `ALLOW_PRIVATE_OUTBOUND=true`.
- `OUTBOUND_ALLOWED_HOSTS` restricts every API, image, download, browser and docs request to exact hostnames.
- Response bodies are capped by `MAX_HTTP_RESPONSE_BYTES`.
- URL policy lives in `src/eva/security/urls.py`.

## Moderation

See [Architecture](Architecture#moderation). Failure policy is a product decision: the deterministic
underage check fails closed, the model check follows `TOS_FAILURE_MODE`, and image API failures fail closed
to a warning message.

## State and secrets

- State files are validated paths (no symlinks, safe permissions) and written with mode 0600.
- Keep `.env` out of version control. It holds the Discord token and API keys.
- Interaction logging is off by default.

## Third parties

CAPTCHA challenge data is sent to NopeCHA when a challenge occurs (enabled by default; disable with
`NOPECHA_ENABLED=false`). Prompts and attachments go to the configured model provider.
