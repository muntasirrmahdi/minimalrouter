# Connect your tool

One local address, two native wires. Point any coding agent at this and every
request is routed across the pool with failover, cooldown and state — the
client keeps its own config, the router owns the keys.

| wire | route | clients |
| --- | --- | --- |
| OpenAI Chat Completions | `POST /v1/chat/completions` | OpenAI SDK, curl, Hermes Agent, OpenCode — anything "OpenAI-compatible" |
| Anthropic Messages | `POST /v1/messages` (also `/messages`) | Claude Code |
| model list | `GET /v1/models` | every client that discovers models |

The base URL is the same for all of them:

```
http://127.0.0.1:8790/v1
```

`minimalrouter doctor` prints the same line on every report:

```
[ ok ] endpoint                 http://127.0.0.1:8790/v1 — point any OpenAI-compatible client here
```

If you moved the port with `MINIMALROUTER_PORT`, use that port in every block
below instead of 8790.

Two rules cover every client:

1. **The API key is any string.** The router holds the pool credentials itself
   and listens on `127.0.0.1` only, so it does not authenticate callers. Put
   `unused` (or anything) wherever a client demands a key.
2. **The `model` must be one of the pool's ids.** List them with
   `curl -s http://127.0.0.1:8790/v1/models`. A request for an id no enabled row
   advertises answers `404 model '<id>' not in pool`. The id is the model the
   upstream serves (for example `kilo-auto/free`), not the row name.

Start the router first: `minimalrouter serve` (or plain `minimalrouter` for the
dashboard), or the `mr` / `mrtr` shortcut the installer links to the same
program.

## curl — the smallest client there is

```sh
curl -s http://127.0.0.1:8790/v1/models | head -c 400   # pick an id

curl -s http://127.0.0.1:8790/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "kilo-auto/free",
       "messages": [{"role": "user", "content": "Reply with exactly: OK"}]}'
```

## Python (the `openai` SDK)

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8790/v1", api_key="unused")
r = client.chat.completions.create(
    model="kilo-auto/free",
    messages=[{"role": "user", "content": "Reply with exactly: OK"}])
print(r.choices[0].message.content)
```

## Hermes Agent

A `providers:` block (the current section name — the older `custom_providers:`
list is still read, but new configs should use `providers:`):

```yaml
# ~/.hermes/config.yaml
providers:
  minimalrouter:
    name: MinimalRouter
    base_url: "http://127.0.0.1:8790/v1"
    model: "openai/gpt-oss-20b"     # any id from /v1/models
    discover_models: true           # fills the model list from /v1/models
```

No key line is needed: the router ignores auth. Then run anything against it:

```sh
hermes --provider minimalrouter -m openai/gpt-oss-20b -z "Reply with exactly: OK"
```

`-z` takes the next word as the prompt, so keep it last in the command.

## Claude Code

Claude Code speaks the Anthropic Messages wire. A settings file keeps the lane
in one place:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8790",
    "ANTHROPIC_API_KEY": "unused",
    "ANTHROPIC_AUTH_TOKEN": "",
    "ANTHROPIC_MODEL": "kilo-auto/free",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

```sh
claude --settings ./mr-claude.json -p "Reply with exactly: OK"
```

Notes that cost real debugging time:

- `ANTHROPIC_BASE_URL` is the bare host. Claude Code appends `/v1/messages`
  itself; a `/v1`-suffixed value doubles the path and 404s.
- The `<model>` must be a pool id, and Claude Code will say
  `[claude-code:unrecognized_model]` on stderr for a non-Claude id. That is a
  notice, not a failure — the turn completes.
- Shell-exported `ANTHROPIC_*` variables only take effect when the default
  `~/.claude/settings.json` has no `env` block; an existing settings file's
  `env` wins over your shell. Prefer `--settings` with the block above.

## OpenCode

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "minimalrouter": {
      "name": "MinimalRouter",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://127.0.0.1:8790/v1" },
      "models": { "kilo-auto/free": {} }
    }
  }
}
```

The model reference is `minimalrouter/<model-id>`. The key is `providers`
(plural) in the current OpenCode docs; older builds used `provider`. OpenCode
was not installed on the machine this page was written on — the block follows
OpenCode's own provider documentation, it was not run here.

## Codex CLI — one wall to know about

Codex's configuration supports custom providers in `~/.codex/config.toml`:

```toml
model = "kilo-auto/free"
model_provider = "minimalrouter"

[model_providers.minimalrouter]
name = "MinimalRouter"
base_url = "http://127.0.0.1:8790/v1"
env_key = "MINIMALROUTER_API_KEY"
```

**The wall:** Codex's current configuration reference documents
`model_providers.<id>.wire_api` as `responses` — *the only supported value* —
and older `wire_api = "chat"` configs are rejected at startup. MinimalRouter
serves the chat-completions wire inward (plus Anthropic Messages); it has no
inbound `/v1/responses` route yet. So a current Codex cannot complete a turn
through this router, and this block is here so the day the inbound Responses
shim ships, the config is already written. Until then use Hermes, Claude Code
or OpenCode above.

## Verified runs

Run against a live router (v1.12.0, 31 Dec 2026) on this machine, in this
order, each proving the full round trip client → `127.0.0.1:8790` → pool row →
response:

| client | wire | what was run | result |
| --- | --- | --- | --- |
| `openai` Python SDK 2.54.0 | chat completions | the Python block above, `kilo-auto/free` | `OK` |
| Claude Code (real binary) | Anthropic Messages | the `--settings` block, `-p "Reply with exactly: OK"` | printed `OK`; router log `OK kilo-auto/free via kilocode-free` |
| Hermes Agent | chat completions | `hermes --provider minimalrouter -m openai/gpt-oss-20b -z "Reply with exactly: OK"` | printed `OK` |

The pool contents differ from machine to machine — substitute an id your own
`/v1/models` lists.
