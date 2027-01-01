# MinimalRouter

[![CI](https://github.com/muntasirrmahdi/minimalrouter/actions/workflows/ci.yml/badge.svg)](https://github.com/muntasirrmahdi/minimalrouter/actions/workflows/ci.yml)

One OpenAI-compatible endpoint over all your free API rows — the router engine is a
single Python file on the standard library, localhost only, with a terminal dashboard
built in. The installer sets up the full Mission Control board (Textual) automatically
in a dedicated venv, so one install gives you the beautiful dashboard out of the box —
no extra steps; if that setup isn't possible (offline / no pip), it falls back to a
stdlib curses board. Provider logins (OAuth device flow) are first-class.

Free tiers are scattered across a dozen providers: each has its own base URL, its own
key, its own rate limit, and its own way of dying quietly. MinimalRouter puts them
behind one endpoint, keeps trying the next row when one fails, and shows you the state
of every row in your terminal.

| | |
|---|---|
| **One endpoint** | Every client that speaks the OpenAI format uses one base URL: `http://127.0.0.1:8790/v1`. No server auth, no lock-in, nothing to install by hand. |
| **Three connection classes** | API key, OAuth device flow, or keyless — one engine path. The class is derived from the row's actual shape, never from a label. |
| **Ordered fallback** | Rows sharing a model id form a chain. 401/402/403/429/5xx/timeout moves to the next row automatically, and the failure envelope carries the upstream's own error message. |
| **Rate-limit discipline** | A 429 row records its `Retry-After` clock (both header forms) and re-enters the chain when it expires, instead of staying deferred forever. A bare 429 runs a jittered `0.5 * 2^n` curve capped at 8 s. Per-row concurrency defaults to 1 (0 = unlimited), and generic OAuth refresh is single-flight so a burst cannot replay a rotating token. |
| **A real terminal dashboard** | Mission Control board out of the box: centered btop-class frame, block-pixel wordmark, 8 pixel-digit stat tiles (rows / models / serving / down / req-per-min / tokens-per-s / error % / uptime) that reconcile: serving + down + unprobed == rows, so no row is ever invisible, a dense table with provider, class, context window, latency, TPS, OK% and a live status vocabulary (OK/COOLDOWN/STALE/DEAD/GATED/EMPTY), multi-row marks with batch test/delete/park, a selected-row panel with TPS+CW gauges, a scrollable event tail, 14 themes (incl. Nous and Claude) + density + motion toggles. The board picks a layout tier from the live terminal height (wordmark and the detail panels scale down on short screens instead of clipping), pins every panel so the route table can never be starved, and `?` opens the full key reference as an overlay; the installer bundles it (Textual, in a dedicated venv), and if that setup isn't possible the core falls back to a stdlib curses board. |
| **One-word provider connects** | An optional presets pack (name → base URL / login endpoints) makes a known tool a single word: `oauth add`, type the name, approve in the browser. The core ships **no presets** — `minimalrouter presets install` (board key `x`) fetches the pack. Unknown tools stay addable by pasting a base URL once. |
| **Native translators** | Providers that need a transformed request (Responses-only gateways, Anthropic-Messages plan lanes) route through sibling transports in the same file — endpoints and identity assets are data, not code. A `/v1/messages` shim lets Claude Code use the same pool; a `/v1/responses` shim does the same for Codex CLI, function-call loop included. |
| **Runs anywhere Python runs** | Linux, macOS, Windows (native `install.ps1` or WSL2). One file, Python 3.8+ (CI tests 3.8–3.14), no database, no web UI, nothing to configure beyond a JSON file of rows. |

## Quick Install

### Linux, macOS, WSL2

```sh
curl -fsSL https://raw.githubusercontent.com/muntasirrmahdi/minimalrouter/main/install.sh | sh
```

Installs to `~/.minimalrouter`, launcher to `~/.local/bin`. If `~/.local/bin` is not on
your `PATH`:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && exec $SHELL
```

After installation:

```sh
minimalrouter        # server + terminal dashboard, one process
mr                   # same program (also `mrtr`) — the installer links both short names
```

### Windows

Native Windows is supported by `install.ps1` (PowerShell). It installs the engine,
the Textual board in a dedicated venv, the bridge asset, and a `.cmd` launcher:

```powershell
irm https://raw.githubusercontent.com/muntasirrmahdi/minimalrouter/main/install.ps1 | iex
```

From a checkout:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Pass `-Curses` to skip the dashboard venv. WSL2 remains the smoothest terminal
experience, but the native path is tested in CI on `windows-latest`.

### From a checkout

```sh
git clone https://github.com/muntasirrmahdi/minimalrouter
cd minimalrouter
sh install.sh        # installs from the checkout, no network needed
```

## Getting Started

```sh
minimalrouter              # dashboard + server
minimalrouter serve        # server only (tmux / systemd / background)
minimalrouter oauth add    # connect a provider account (device flow)
minimalrouter oauth list   # profiles, class, connection state
minimalrouter refresh      # force OAuth token refresh (all, or one id)
minimalrouter stop         # stop the running instance by verified PID
minimalrouter update       # update the installed code to the newest release
minimalrouter -h           # usage (-v for version)
```

The seeded rows file ships with a keyless free-tier entry first — `kilocode-free`
works with no setup at all — plus entries that need a key, which stay `unknown` until
you give one. A failed row never blocks the others.

Add your first provider from the dashboard:

1. Press `a`
2. Paste the base URL, for example `https://api.groq.com/openai/v1`
3. Paste your API key (leave blank for a keyless endpoint), press Enter
4. Model id is optional: leave it empty and every id the provider's `/v1/models`
   advertises is fetched and added — typing an id (or a row name) adds just that one.
   A gateway that serves only `/v1/responses` is detected and saved with
   `api_mode: responses`; a client-gated gateway needs its accepted identity in the
   optional user-agent field
5. The row is tested first; nothing is saved unless a real completion passes

Or connect an account instead of a key: `minimalrouter oauth add`, type the tool's
name (with the optional presets pack installed, known tools pre-fill from it),
approve in the browser, and the profile's models join `/v1/models`.

## Three connection classes

One engine path, three ways a row gets its credential. The class is **derived from the
row's actual shape**, never from a label — a row cannot claim to be keyless to skip
auth, or OAuth to borrow a token.

| Class | How it authenticates | Where it lives | How to add |
|---|---|---|---|
| **API** | a key or `key_env` | `rows.json` | dashboard `a`, `minimalrouter add`, or `POST /api/add` |
| **OAuth** | device-flow token | profile + `oauth.json` | `oauth add` then `oauth <id>` |
| **Keyless** | nothing (no Authorization header) | `rows.json` with empty key | `minimalrouter add` / `POST /api/add` without a key |

`GET /health` returns a `classes` count, `GET /api/state` returns `class` per row, the
dashboard shows a CLASS column, and `oauth list` prints each profile's class. Keyless
is not a separate auth mechanism in code — it is the existing file-row path with no
credential.

Rows may also carry `disabled: true` (parked: visible on the board, never served — the
`e` key toggles it, or `POST /api/disable`) and `context_length` (a per-row context-window
override). The CW column resolves per-row override first, then what the upstream's
`/v1/models` publishes (learned by `f` / boot catalog reads), then a curated table of
officially documented windows — and renders `-` when none knows. It never guesses.

## Use it from any client

```sh
curl http://127.0.0.1:8790/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"kilo-auto/free","messages":[{"role":"user","content":"hi"}]}'
```

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8790/v1", api_key="unused")
print(client.chat.completions.create(
    model="kilo-auto/free",
    messages=[{"role": "user", "content": "hello"}],
).choices[0].message.content)
```

Most coding agents accept a custom OpenAI endpoint: base URL
`http://127.0.0.1:8790/v1`, any string as the API key, a model id from `/v1/models`.
Hermes Agent provider block (the `providers:` section — the older
`custom_providers:` list is still read, but new configs should use this shape):

```yaml
providers:
  minimalrouter:
    name: MinimalRouter
    base_url: "http://127.0.0.1:8790/v1"
    model: "kilo-auto/free"
    discover_models: true
```

Claude Code speaks the Anthropic `/v1/messages` format. MinimalRouter serves a shim
at `POST /v1/messages`: request/response and SSE translation, including
`tool_use`/`tool_result` blocks, routed through the same row chain.

Codex CLI speaks only the OpenAI Responses wire (`wire_api = "responses"`). MinimalRouter
serves a shim at `POST /v1/responses`: request/response and event-sequence translation,
including Codex's function-call tool loop, routed through the same row chain.

Per-client copy-paste blocks — Hermes, Claude Code, OpenCode, Codex CLI, and the runs
that verified them — live in [docs/connect.md](docs/connect.md).

## CLI quick reference

| Command | Purpose |
|---|---|
| `minimalrouter` | dashboard + server in one process (the installer also links `mr` and `mrtr` to it) |
| `minimalrouter serve` | headless server |
| `minimalrouter add <base-url>` | add a row from the terminal: fetch `/v1/models` when no model id is given, probe one candidate, save only after a real completion — the same gate as board key `a` (`--key`, `--key-env`, `--keyless`, `--model`, `--name`, `--api-mode`, `--user-agent`) |
| `minimalrouter stop` | stop by verified PID (never a pattern match); clears a stale pid file only after the PID is proven dead |
| `minimalrouter refresh [id]` | force OAuth refresh now; providers with no refresh token say so plainly |
| `minimalrouter oauth add` | create a profile (registry name or a base URL once) |
| `minimalrouter oauth <id>` | sign in: prints URL + code, waits for browser approval |
| `minimalrouter oauth list` / `oauth rm <id>` | inspect / remove profiles |
| `minimalrouter presets install` | install the optional presets pack (the core ships none) into `~/.minimalrouter/provider-registry.json`. `presets status` lists what is installed; `presets remove` empties it (a backup is kept) |
| `minimalrouter doctor` | self-diagnose the install: launcher, venv, rows, OAuth expiry, registry, ports, perms — never spends a token |
| `minimalrouter doctor --fix` | apply the safe reversible repairs: stale pidfile, `chmod 600` on secret files, launcher exec bit, launcher pin to an existing dashboard venv, missing dashboard module, missing zcode bridge asset, registry device-flow fields |
| `minimalrouter fix` | same as `doctor --fix` |
| `minimalrouter doctor --coverage` | print the auto-fix coverage table (catalogue / observed / history-weighted) |
| `minimalrouter update` | update the installed code to the newest release (`main`, the same ref the installer uses). Code only — rows, OAuth profiles, tokens, registry and board preferences are never touched. Version-parsed and AST-checked before anything is replaced, old files backed up, atomic writes |
| `minimalrouter update --check` | report installed vs published without writing; `--force` re-installs the published file |
| `minimalrouter -h` / `-v` | usage / version |

Mission Control keys: Up/Down move the cursor (or scroll EVENTS when `Tab` has
focused it), `space` marks rows, `t` tests the marked rows (the cursor row when
nothing is marked), `T` tests every enabled row, `r`/`R` refresh one / all OAuth
tokens, `f` re-fetches every catalog (learns context windows), `a` adds a row
in-board, `x` installs the presets pack (the core ships none — the pack is
fetched from the repo), `d d` deletes (second press within 4s confirms), `e` disables/enables
marked rows (parked rows stay on the board, routing skips them), `y` copies the
selected row's MODEL id untruncated (`Y` the row name, `u` the base URL) — the
table clips long ids to fit the column, and drag-selecting one would copy the
ellipsis, which pastes as a broken value, `p`/`P` theme next/prev, `v` density,
`m` motion on/off, `i` group rows by provider, `/` filters rows by name / provider /
model (Esc clears), `s` cycles the sort (file → latency → TPS → OK% → quota), `o`
opens pool totals since boot (requests, tokens, errors, avg ms), `?` help, `q` quit
(stops the server). The SELECTED panel shows the row's quota/retry meter
(`QUOTA 190M left · resets in 4h 12m`, or `QUOTA — (no meter)`), `RETRY in 2s` while
a retry clock runs, and its since-boot `REQ · TOK · ERR` counters; a cooling row's
STATUS reads `COOL 25s`.

The curses fallback keeps: Up/Down, `t`, `a`, `x`, `d`, `r`, `q`, Esc.

Board trouble? Run `minimalrouter doctor` outside the board: it diagnoses the
install, never spends a token, and `minimalrouter fix` applies the safe repairs.
`minimalrouter doctor --coverage` prints how much of the catalogue doctor can
actually repair automatically.

## Environment

Every knob is an environment variable; the defaults are what a normal install runs.

| Variable | Default | What it does |
|---|---|---|
| `MINIMALROUTER_PORT` | `8790` | listener port (127.0.0.1 only) |
| `MINIMALROUTER_TUI` | `auto` | `auto` \| `textual` \| `curses` — which board to try |
| `MINIMALROUTER_PROBE_INTERVAL` | `600` | seconds between background row probes; `0` = boot probe only |
| `MINIMALROUTER_PRE_ROTATE_INTERVAL` | `300` | seconds between OAuth pre-rotation passes; `0` disables |
| `MINIMALROUTER_PRE_ROTATE_SKEW` | `300` | refresh a token when it dies inside this many seconds |
| `MINIMALROUTER_ROW_CONCURRENCY` | `1` | in-flight requests allowed per row; `0` = unlimited |
| `MINIMALROUTER_ROW_SLOT_TIMEOUT` | `30` | seconds a request waits for a busy row slot before the chain moves on |
| `MINIMALROUTER_MAX_WORKERS` | `64` | request worker threads; `0` = unlimited |
| `MINIMALROUTER_LOG_MAX_BYTES` | `5242880` | log rotates at this size; `0` disables rotation |
| `MINIMALROUTER_CLIENT_TIMEOUT` | `60` | socket timeout for a client connection — a stalled request is dropped |
| `MINIMALROUTER_MAX_BODY_MB` | `32` | largest request body accepted; a bigger one gets HTTP 413 |

## API

Base URL `http://127.0.0.1:8790/v1`. No server authentication: any string works as an
API key from your own machine. Provider logins are separate (OAuth profiles).

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/chat/completions` | OpenAI-format chat, streaming and non-streaming |
| POST | `/v1/messages` | Anthropic Messages shim for Claude Code: request/response + SSE translation, tool_use/tool_result blocks; routes through the same row chain |
| POST | `/v1/responses` | OpenAI Responses shim for Codex CLI: request/response + SSE event-sequence translation, function-call loop; routes through the same row chain |
| GET | `/v1/models` | every pooled model id |
| GET | `/health` | rows, models, classes, disabled count, serving/blocked, port |
| GET | `/api/state` | rows + per-row state (provider, cw, tps, ok%, requests/tokens/errors, quota, retry_at, disabled) + pool stats (req/min, tok/s, err%, uptime, since-boot totals, avg ms) + probe progress + version + `presets` (installed count) + `proc` (rss_mb, threads) — what the dashboard reads |
| POST | `/api/test` | `{base, key, model}` probe, does not save |
| POST | `/api/fetch_models` | `{base, key}` returns the provider's model ids |
| POST | `/api/presets/install` | fetch the presets pack and merge it into the local registry; returns `{ok, installed, kept}` — the board key `x` calls this |
| POST | `/api/add` | `{base, key?, key_env?, model?, name?, api_mode?, user_agent?}` tests, then saves — the same gate `minimalrouter add` calls. No model = fetch `/v1/models` and add the set (capped at 25 ids); one candidate must pass a real completion first. `key_env` stores the variable NAME and the value resolves at runtime |
| POST | `/api/remove` | `{name}` |
| POST | `/api/disable` | `{name, disabled?}` park/restore a row — routing skips parked rows |
| POST | `/api/refetch` | re-read every enabled base's `/v1/models` (learns context windows) |
| POST | `/api/refresh` | `{provider?}` force refresh; absent = every profile |

Streaming is a passthrough: `"stream": true` returns the provider's SSE chunks byte for
byte, including reasoning deltas. When a whole chain fails, the 502 envelope carries
the last row's error **including a snippet of the upstream's own response body**, so
the vendor's actual reason (and its suggested fix) survives the router boundary.

## Documentation

| Document | What's covered |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Engine map, request lifecycle, class system, translators, OAuth layer, lifecycle commands |
| [docs/connect.md](docs/connect.md) | Point your coding agent at the pool: copy-paste blocks per client, the Codex CLI block, and the verified runs |
| [docs/providers.md](docs/providers.md) | Rows, fallback, registry, device-flow profiles, per-provider status and the traps that actually bite |
| [docs/development.md](docs/development.md) | Live-vs-repo workflow, offline tests, the live verification battery, release checklist |
| [docs/systemd.md](docs/systemd.md) | Optional systemd user unit (`install.sh --systemd`) |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Ground rules, code style, adding a provider, PR process |
| [SECURITY.md](SECURITY.md) | Trust model, scope, reporting, deployment hardening |

## Provider status

Free upstreams rot independently of the router; the full, dated status table lives in
[docs/providers.md](docs/providers.md). Current shape (2026-11-19):

- **Working:** seeded keyless `kilocode-free`; Groq free tier; Nous Portal `:free`
  models; the zcode plan lane through its native translator; several kilocode models
  that serve keyless-open upstream.
- **Client-gated (auth works, routing refused):** `omnirush`
  (`official_client_required`), `opencode` free tier (sidelined). A valid token does
  not imply a routable client — the router reports these honestly instead of pretending.
- **Removed:** `dl` (Directionally Local) — dropped from the pool and the registry
  2026-11-19 after its free device tokens became client-gated (403 `dl_only`). The free
  models still work inside the dl CLI itself; a paid dl API key is the only router-side
  path back.
- **Needs action:** `inference.sh` (connected, $0.00 balance — credits required);
  `freebuff` (personal loopback bridge, login required, ToS-risky — not shipped in
  this repo).

## Architecture

One file, three layers: a row chain (file rows + OAuth profile rows, read per
request), a credential-class derivation that no label can spoof, and sibling
transports for providers whose gateway needs a transformed body. Endpoints and
identity assets are data (`presets/provider-registry.json` — the optional presets
pack, `oauth-providers.json`, `bridges/`), never provider names in code. Full map:
[docs/architecture.md](docs/architecture.md).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| every row 404s | base URL already ends in `/v1` twice | the router normalises this; if it persists, check the provider path |
| 200 with empty content | reasoning model spent the token budget before writing | raise `max_tokens` to 200 or more |
| 429 on a `:free` row | provider rate limit | transient; the chain moves on, or add another row |
| 403 on every call | key group, plan gate, or client gate | read the upstream body in the error envelope — it names the gate |
| 402 | empty wallet or abuse gate | top up, or drop the row |
| `cannot bind 127.0.0.1:8790` | another instance is running | `minimalrouter stop`, or set `MINIMALROUTER_PORT` |
| dashboard shows SERVER OFFLINE | the API is not answering | the process died; check `~/.minimalrouter/minimalrouter.log` |

## Files

```
~/.minimalrouter/minimalrouter.py             the whole tool
~/.minimalrouter/rows.json                    your rows (chmod 600)
~/.minimalrouter/rows.example.json            template copied on first install
~/.minimalrouter/oauth-providers.example.json generic OAuth profile template
~/.minimalrouter/provider-registry.json       installed presets — empty unless
                                              `minimalrouter presets install` (optional)
~/.minimalrouter/oauth-providers.json         personal provider profiles
~/.minimalrouter/oauth.json                   local OAuth tokens (chmod 600)
~/.minimalrouter/minimalrouter.log            per-request OK/FAIL log (rotates at 5 MB)
~/.minimalrouter/minimalrouter.pid            pid file (mode 600, cleared on stop)
~/.local/bin/minimalrouter                    launcher (Unix)
~/.local/bin/minimalrouter.cmd                launcher (Windows, install.ps1)
```

## Uninstall

```sh
rm -f ~/.local/bin/minimalrouter
rm -rf ~/.minimalrouter
```

Windows PowerShell:

```powershell
Remove-Item "$env:USERPROFILE\.local\bin\minimalrouter.cmd"
Remove-Item -Recurse "$env:USERPROFILE\.minimalrouter"
```

## Roadmap

- **2.0.0:** presets auto-materialise a profile (a MAJOR contract change, not a
  patch). Presets live in the optional pack (`presets/provider-registry.json`), so
  the list grows without a core release; each entry must be a real device flow,
  live-probed.
- **2.5+:** an in-box agent that can fix terminal problems, after its own spec.

## Contributing

Contributions are welcome — read [CONTRIBUTING.md](CONTRIBUTING.md) first. The two
ground rules: the core stays one Python file on the standard library, and provider
names/endpoints stay in data, never in code. Search existing issues and PRs before
opening one; run the offline tests (`python -m unittest discover -s tests`) and the
flow you changed before submitting.

## Community

- [Issues](https://github.com/muntasirrmahdi/minimalrouter/issues) — bugs and feature requests (use the templates)
- [Security advisories](https://github.com/muntasirrmahdi/minimalrouter/security/advisories/new) — private vulnerability reports, see [SECURITY.md](SECURITY.md)
- [Releases & changelog](https://github.com/muntasirrmahdi/minimalrouter/releases) — versioned releases; the full history is in [CHANGELOG.md](CHANGELOG.md)

## License

MIT. See [LICENSE](LICENSE).
