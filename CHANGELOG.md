# Changelog

All notable changes to MinimalRouter are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The version
lives in exactly one place — `__version__` in `minimalrouter.py` — and `-v`, the HTTP
`server_version`, and the git tag all derive from it. A CI test asserts they never drift.

Semver policy for this tool: **MAJOR** when the client-facing contract breaks (the
OpenAI-compatible request/response shape, the endpoint, or the install command); **MINOR**
for backward-compatible features (new providers, classes, dashboard capability, CLI verbs);
**PATCH** for fixes only.

## [1.13.1] — 2027-01-02

Fixes the device-login poll loop. Kilo Code's device flow answers with BOTH a
`code` and a `device_code`, and only `code` is accepted by the poll endpoint —
polling `device_code` gets `410 Gone`, which the GET branch swallowed as a
transport hiccup, looping the whole 10-minute deadline and then reporting the
raw HTTP error. Two approvals were lost this way; a third would have been too.

### Fixed

- **Profile-controlled poll id (`poll_id_field`).** The id that goes in the poll
  is now named by the profile (default stays `device_code`); Kilo's profile
  carries `poll_id_field: "code"`, matching what `GET /api/device-auth/codes/{code}`
  actually accepts (202 pending → 200 `{status:"approved", token}`).
- **A terminal answer on the GET poll stops the loop immediately.** A `410`/`403`
  that arrives as an HTTP error is now parsed as the poll answer it is: `expired`
  and `denied` (plus a bare 410) raise at the first answer instead of burning the
  deadline, and the error message names the state.
- **A credential's own JWT `exp` claim decides expiry.** When the answer states
  no `expires_in`/`expiresAt`, the engine now decodes the token's JWT claims
  (no signature verification, expiry read only): an `exp` claim is stored as-is
  (Kilo's login tokens are 30-day JWTs — measured 2027-01-02: iat->exp 2,592,000 s),
  a JWT with no `exp` claim stores `expires_at: 0` and never expires (the zcode
  convention), and only a non-JWT opaque token keeps the conservative one-hour
  fallback — instead of stamping `now + 3600` and reporting a live token dead an
  hour later.
- **`oauth add` carries `poll_id_field`** from the registry entry into the profile,
  so a fresh add of a curated tool keeps the flow's real poll id.
- `docs/providers.md`: the profile table documents `poll_id_field`, the poll
  contract documents terminal answers and JWT-expiry resolution.

Tests: `TestV1131DeviceFlowFixes` (8) — poll id naming, default preservation,
410/403 fast-stop (timed), JWT exp, no-exp JWT, opaque fallback, helper edges.
364 tests both lanes; sabotage run against the pre-1.13.1 engine fails 5 + 1 error.

## [1.13.0] — 2027-01-02

Adds the inbound OpenAI Responses wire. Codex CLI's configuration accepts only
`wire_api = "responses"`, so until now a Codex could not complete a turn
through this router. `POST /v1/responses` now translates every request to chat
and runs the same row chain — a Codex turn, including its shell tool loop,
completes through the pool.

### Added

- **`POST /v1/responses` — OpenAI Responses wire (Codex CLI).** The request is
  translated to chat (`input` as a string or message / function_call /
  function_call_output items, `instructions`, function tools, `tool_choice`,
  `max_output_tokens`) and the answer is translated back: a Response object
  whose `output` carries `output_text` / `function_call` items with usage in
  Responses token names, or the Responses SSE sequence
  (`response.created` … `response.output_text.delta` …
  `response.completed`) when `stream` is true. Only fields with a chat
  equivalent go upstream; `reasoning`, `store`, `include`, `prompt_cache_key`
  and `client_metadata` are dropped.
- **Verified with the real client, not a mock:** codex-cli 0.180.0 completed a
  text turn (`codex exec "Reply with exactly: OK"` → `OK`) and a tool loop
  (`Run the shell command 'echo hello-from-codex'…` → codex ran
  `/bin/bash -lc`, its `function_call_output` came back as a chat `tool`
  message, and the turn finished with `hello-from-codex`). The runs and their
  evidence are in [docs/connect.md](docs/connect.md).

Known limits of the shim: Codex's `namespace` and `web_search` tool kinds have
no chat shape and are dropped (the `function` tools — `exec_command`,
`write_stdin`, `view_image`, `list_agent_models` — are carried), and the event
stream is emitted from a buffered upstream completion (one text delta, not
token-by-token).

### Fixed

- **The Responses SSE head speaks HTTP/1.1 with `Connection: close`.** Codex's
  HTTP client rejects `Transfer-Encoding: chunked` on an HTTP/1.0 response;
  measured as `stream disconnected before completion: error sending request`
  across five reconnects. That one response overrides the server's HTTP/1.0
  framing; the rest of the server is unchanged.

## [1.12.1] — 2027-01-01

Fixes from the v1.12.0 end-to-end audit: concurrent `minimalrouter add`
processes could lose a row, a wrong-typed `/v1/messages` image block answered
500 instead of 400, and the connect page's "Verified runs" table is corrected
to the commands and evidence that actually ran.

### Fixed

- **Concurrent `minimalrouter add` processes no longer lose rows (audit
  F-A1).** `write_rows()` wrote through ONE fixed `rows.json.tmp` and
  `ROW_LOCK` is a `threading.Lock` (process-local), so two CLI adds running at
  once collided — measured: 5/8 two-process trials lost a row, 6-way kept 4/6
  with `FileNotFoundError` on the shared temp. Every row/registry/oauth write
  now goes through a unique `mkstemp` temp + `os.replace` (`_atomic_write_core`),
  and all rows.json read-modify-write sites (add, remove, disable, the startup
  seed) run under `rows_write_lock()` — the existing thread lock plus a
  cross-process sidecar lock (`flock` on POSIX, `msvcrt.locking` on Windows)
  on `rows.json.lock`. 6 concurrent CLI adds now land all 6 rows.
- **`/v1/messages` with a non-object image `source` is a 400 (audit F-A6).**
  The Anthropic shim read `source` with `.get()` without a type check; an
  integer source raised `AttributeError` through to a 500. The converter now
  refuses it with `image block 'source' must be an object`.
- **`oauth add` registry writes now chmod 0o644 (audit F-A4).** The inline
  registry writer skipped the mode; it goes through `_write_provider_registry`
  like every other registry write.
- **`minimalrouter add` docstring says `<base-url>`** (audit F-A5), and the
  README's `add` row lists `--keyless`.

### Docs

- **`docs/connect.md` "Verified runs" corrected (audit F-A2).** The Hermes row
  cited `-m openai/gpt-oss-20b`, which was refused upstream both times it was
  tried (the printed OK came from a fallback); the verified command is
  `-m kilo-auto/free` (router log `OK kilo-auto/free via kilocode-kilo-auto-free
  stream 31.8s`, state.db billing row at `127.0.0.1:8790`). The Claude Code row
  cited a router-log `OK` line the `/v1/messages` path never writes; its
  evidence is the pool request counter (`total_req` 27 → 28).

### Tests

- `TestV1121ConcurrencyAndShim` (5 tests): 6 concurrent CLI `add` processes
  keep every row; 6 processes × 60 locked read-modify-writes lose no update;
  unique-temp mechanics; `/v1/messages` image source 400; registry write mode
  0o644. 344 tests (264 core + 80 dashboard).

## [1.12.0] — 2026-12-31

Terminal parity and a connect page: add a row without the board, type `mr`
instead of the full name, and point any client at one documented endpoint.

### Added

- **`minimalrouter add <base-url>`.** The board's `a` key from a shell, with no
  server running: the base's own `/v1/models` is fetched when no model id is
  given, one candidate must pass a real completion before anything is written,
  the wire mode is auto-detected, and the verified id leads the saved set.
  Options: `--key`, `--key-env VAR` (stores the NAME — the value resolves from
  `~/.hermes/.env` at runtime, so the secret never enters `rows.json`),
  `--keyless`, `--model`, `--name`, `--api-mode`, `--user-agent`. `POST /api/add`
  and the CLI now call one shared gate (`add_rows_from_base`), so the board and
  the terminal cannot drift apart.
- **`mr` and `mrtr` shortcuts.** The installers link both names beside the
  launcher — symlinks to it on POSIX, so one repin covers all three names;
  `.cmd` copies on Windows. A name already held by a foreign file is never
  clobbered.
- **"Connect your tool" page** (`docs/connect.md`): copy-paste blocks for
  curl / the `openai` SDK / Hermes Agent / Claude Code / OpenCode against
  `http://127.0.0.1:8790/v1`, the Codex CLI wire note (Codex currently accepts
  only `wire_api = "responses"`; this router serves chat completions inward),
  and the runs that verified three real clients end to end.

### Changed

- `doctor` prints an `endpoint` line on every report:
  `http://127.0.0.1:8790/v1 — point any OpenAI-compatible client here`.
- `doctor` gained a `shortcut` check: a missing `mr`/`mrtr` name is a WARN with
  a fix, `doctor --fix` creates the names, and a foreign file holding one is
  reported and left alone. Catalogue is now 26 ids (`shortcut` fixable).
- README: the Hermes example now shows the current `providers:` block (the
  legacy `custom_providers:` list is still read, but it is no longer the
  documented shape); the CLI quick reference lists `add` and the short names.
- Tests: 339 (13 new — the CLI add gate, `--key-env` storage, an end-to-end
  `add` against a loopback upstream, the endpoint line, the shortcut check and
  its repair). CI's install-smoke asserts the `mr`/`mrtr` names exist and run.

## [1.11.0] — 2026-12-31

Presets leave the core: the provider registry is now an optional pack you install.

### Changed

- **The core ships no presets.** The repo's `provider-registry.json` moved to
  `presets/provider-registry.json` (the presets pack); the installers no longer
  seed `~/.minimalrouter/provider-registry.json`, so a fresh install has no
  provider list at all. The generic paste-a-base-URL path (model list fetch,
  protocol autodetect, test-before-save) is untouched.
- `doctor`: an empty registry is the normal fresh-install state (OK, not FAIL);
  the `--fix` repair path restores device-flow fields from the presets pack.

### Added

- **`minimalrouter presets install | status | remove`.** `install` fetches the
  pack (local checkout first, else `main`), validates every entry (a pack entry
  without `base_url` fails loudly and changes nothing) and merges it into the
  local registry: pack entries win for the ids they define, entries you added
  yourself are kept. A backup of the old registry is written first. `status`
  lists what is installed; `remove` empties the file (a backup is kept).
- **Board key `x`** (Mission Control and the curses fallback) and
  `POST /api/presets/install` install the pack from inside the board
  (`{ok, installed, kept}`). `/api/state` carries `presets` (installed count).
  The empty board reads "no rows — press a to add one; x installs the presets pack".

### Tests

- `TestV1110PresetsPack` (11 tests): fresh-install empty, install merge + own
  entries kept, backup kept, a malformed/empty pack rejected without touching the
  registry, remove, status, the real checkout pack, the state count + the
  `/api/presets/install` route, and the CLI in a throwaway HOME.
- `TestDoctor.test_an_empty_registry_is_the_normal_fresh_install_state`.
- `TestPresetsKeyV1110` (2 tests): board key `x` calls the route; the help modal
  names the key.
- CI: install-smoke asserts a fresh install has no `provider-registry.json`;
  the JSON-integrity step also parses `presets/*.json`. 326 tests.

## [1.10.5] — 2026-12-21

Installer fix: the documented one-line Windows install now works.

### Fixed

- **`install.ps1` failed when run through the documented `irm … | iex` one-liner.**
  `Fetch` built its local-checkout lookup path with `Join-Path $PSScriptRoot $Rel`, but
  inside `irm | iex` there is no script file, so `$PSScriptRoot` is empty and PowerShell
  stopped with `Cannot bind argument to parameter 'Path' because it is an empty string.`
  before downloading anything. `Fetch` now skips the local lookup when `$PSScriptRoot`
  is unset; a checkout run (`-File .\install.ps1`) behaves exactly as before.

### Tests

- The Windows CI job now also installs through the `iex` path (script text, no script
  file) — the previous `-File`-only smoke never exercised it.

## [1.10.4] — 2026-12-21

Pass-2 audit closure: the Python 3.8 claim is now CI-tested, and a successful OAuth
refresh is logged.

### Fixed

- **CI now tests Python 3.8, 3.9 and 3.10 as well** (on ubuntu-22.04) — the README's
  "Python 3.8+" claim was only covered by 3.11–3.14. The matrix now runs 3.8–3.14.
- **A successful OAuth token refresh now writes a log line** (`OAUTH-REFRESH <id> ok
  (new expiry in N s)`); before, only failures were logged, so a rotation was
  invisible in the log.

### Tests

- `TestV1104RefreshLog` — asserts the success line. 312 tests.

## [1.10.3] — 2026-12-21

Security hardening from the pass-2 audit: the localhost router now refuses to be driven
by a web page or a rebound DNS name.

### Fixed

- **Cross-origin browser requests are refused (403).** The server had no Origin check:
  a malicious page could POST to `http://127.0.0.1:8790/api/remove` (or /api/add,
  /api/disable, /v1/chat/completions) with `Content-Type: text/plain` — a "simple"
  request no CORS preflight blocks — and the router executed it (verified live:
  `Origin: https://evil.example` + text/plain POST → 200). Any `Origin` whose host is
  not localhost now gets 403 "cross-origin request blocked". Non-browser clients
  (curl, SDKs) send no Origin and are unaffected; a localhost page origin is allowed.
- **DNS rebinding is refused (403).** Any `Host` header other than a loopback name
  (`127.0.0.1`, `localhost`, `[::1]`) now gets 403 "forbidden Host" — a page from a
  domain that resolves to 127.0.0.1 can no longer talk to the router with its own
  Host. A missing Host (HTTP/1.0 clients) still passes.
- **A chunked request body gets a clear 411** ("chunked request bodies are not
  supported — send a Content-Length") instead of being treated as an empty body and
  answered with a confusing 404.

### Tests

- `TestV1103LocalhostGuard` (7 tests): foreign Host 403, loopback Host variants pass,
  cross-origin Origin 403, Origin null 403, localhost Origin passes, no-Origin passes,
  chunked body 411.

## [1.10.2] — 2026-12-21

Docs truth pass + small fixes from the same v1.x core audit.

### Fixed

- **`oauth list` no longer calls an expired token "connected".** It checked only
  for the presence of `access_token`; a token whose `expires_at` had passed read
  as connected. The state now goes through `token_live()`: connected / expired /
  not connected.
- **Docs corrected to the shipped surface.** `docs/architecture.md` said
  `load_env()` reads the process env first (it reads `~/.hermes/.env` only — a
  shell export never reaches the engine) and that token liveness goes through
  `token_live()` (the request path uses a 60 s expiry margin; `token_live()` is
  the shared no-expiry rule); the HTTP handler map now describes the 1.10.1
  firewall. README gained an Environment section (all 11 env vars) and says
  "Python 3.8+ (CI tests 3.11–3.14)". `minimalrouter -h` names the two
  remaining env knobs (`MINIMALROUTER_PRE_ROTATE_SKEW`,
  `MINIMALROUTER_ROW_SLOT_TIMEOUT`).

### Removed

- Dead code: `oauth_post()` and `run_server()` had no callers.

### Tests

- `TestOAuthListState` (3 tests: expired / live / no-expiry token). 304 tests.

## [1.10.1] — 2026-12-21

Core hardening from the v1.x end-to-end audit (v1.10.0 baseline).

### Fixed

- **A bad request can no longer kill its connection.** `do_GET`/`do_POST` had no
  exception firewall: a wrong-typed field, a non-object JSON body or a malformed
  Content-Length raised inside the handler, the thread printed a traceback and
  the client got a dropped socket with no HTTP reply at all (9 of 23 malformed
  payloads in the audit). Every unexpected error is now a JSON 500 with a log
  line, expected client errors are 400s, and `/api/add`, `/api/test`,
  `/api/fetch_models`, `/api/refresh`, `/api/remove`, `/api/disable`,
  `/v1/chat/completions` and `/v1/messages` reject wrong-typed fields
  (`field 'x' must be a string`); a bad `max_tokens` in the Anthropic shim
  falls back to 1024 instead of raising.
- **Content-Length is validated and the body is bounded.** `int()` over a
  garbage header crashed the handler; any value was read into memory as-is.
  Bad values → 400, a body over `MINIMALROUTER_MAX_BODY_MB` (default 32) → 413
  before a byte is read, a short body → 400.
- **A stalled client can no longer pin a worker thread.** No socket timeout
  existed: 3 half-open requests held 3 threads indefinitely (measured 4→7).
  Every connection now carries `MINIMALROUTER_CLIENT_TIMEOUT` (default 60 s);
  a body read that times out answers 408.
- **`record_state` is race-free.** It was a lockless read-modify-write: 8
  threads x 4000 calls counted 26,693 of 32,000 (the audit probe at 8x2000 lost
  9.6%). The per-row counters, hist/recent and fail streak now update under
  STATE_LOCK (and `/api/remove` pops under the same lock).
- **A mid-stream failure no longer writes a second response.** When a stream
  had already sent its 200 head and the upstream then failed, the failover loop
  recorded the failure and went on to the next row, writing a second
  `HTTP/1.0 200` head inside the first response's body. A committed response
  now closes the connection instead.
- **The board keeps `grouped` when p/P/v/m are pressed.** Those keys called
  `save_prefs(...)` without the `grouped` argument, so the persisted grouped
  view silently reset to false.

### Added

- `MINIMALROUTER_CLIENT_TIMEOUT` (seconds, default 60) and
  `MINIMALROUTER_MAX_BODY_MB` (default 32) — named in `minimalrouter -h`.

### Tests

- `TestV1101Hardening` (11 tests): invalid Content-Length, non-object body,
  wrong-typed fields, v1 type checks, bad max_tokens, the 500 firewall, 413
  body cap, the declared client timeout + a live stalled-client close, the
  record_state concurrency gate (fails pre-fix: 8x4000), and the mid-stream
  no-second-reply gate. Dashboard: a p/v/m key test keeps the grouped pref.
  301 tests OK on both interpreters.

## [1.10.0] — 2026-12-20

### Added

- **Quota / retry meters on the board.** `/api/state` already carried `quota`,
  `retry_at` and `retry_source` per row and nothing rendered them. The SELECTED
  panel now shows `QUOTA 190M left · resets in 4h 12m` (or `QUOTA — (no meter)`
  when the upstream sent none — a 0 renders only when the header said 0) and
  `RETRY in 2s` while a retry clock runs; a cooling row's STATUS cell reads
  `COOL 25s`; the grouped header sums remaining quota per provider
  (`▸ Kilo Code · 3 rows · 2 serving · 1.9M left` — never across providers).
- **Per-row lifetime counters.** Client traffic through /v1 bumps
  `requests/tokens/errors` per row (probes and /api/test do not) — shown in
  the SELECTED panel as `REQ 412 · TOK 1.2M · ERR 3`, since boot.
- **Pool totals since boot.** `note_req` now keeps monotonic totals
  (`total_req`, `total_tok`, `total_err`, `avg_ms` in pool_stats) and the `o`
  modal shows them.
- **Filter + sort.** `/` opens a one-line filter (name / provider / model,
  Esc clears); `s` cycles the sort: file → latency → TPS → OK% → quota. The
  selection follows the row name, not the index.
- **Device line.** `/api/state` carries `proc` {rss_mb, threads} (Linux
  /proc/self/status); the mast shows `37 MB · 6 thr`. No CPU% sampler.
- **Grouped view persists** in dashboard.json (`grouped` prefs field).

### Changed

- SELECTED panel grew one line (6 → 7) for the quota/counters line; the
  geometry pin moved to 7.

## [1.9.7] — 2026-12-20

### Fixed

- **The probe now uses a translator row's own transport.** `probe()` sent every
  row through the plain OpenAI-chat `upstream()` path, so a `zcode` row (an
  Anthropic-Messages plan lane) and an `omnirush` row (Responses-only, client-
  policed) were probed at the wrong URL and read a 404 forever — `probe_all`,
  `/api/test` and the dashboard test key reported those rows DOWN for a
  transport mismatch that had nothing to do with the row. The probe now
  dispatches `api_mode` zcode/omnirush rows through `chat_from_zcode()` /
  `chat_from_omnirush()` exactly as the client path does, reports an empty
  translator reply as a failure ("empty content"), and `probe_auto()` no
  longer tries the Responses fallback for a translator row.
- **Doctor reads the real pidfile format.** `write_pidfile()` writes
  "pid port" but the doctor parsed the whole line with int() — the real file
  read as "no pidfile", so a live server showed the "no pidfile" warning and
  a stale pidfile was reported as "none (clean state)" (and `doctor --fix`
  could never clear it). Doctor now reads the first field.

### Tests

- TestProbeTranslatorDispatchV197 pins the zcode/omnirush dispatch, the
  empty-text failure, and the no-Responses-retry rule; two doctor tests use
  the writer's own "pid port" format; two dashboard tests no longer assume
  port 8790 is free (they failed whenever the user's router was running).

## [1.9.6] — 2026-12-01

### Fixed

- **The Anthropic shim forwards `model`.** `anthropic_to_openai()` built the
  upstream body without `model`, so `/v1/messages` worked only on upstreams
  that tolerate a missing model and answered 502 on strict ones (Groq 400
  `'model' : property 'model' is missing`). Verified live on both the
  non-stream and stream paths: 200 with Anthropic `content`/`stop_reason`.
- **Quit no longer hangs the terminal.** Boot probes ran on ThreadPoolExecutor
  workers, which `concurrent.futures` joins at interpreter shutdown — quitting
  the dashboard while probes were still blocked on slow upstreams kept the
  process alive 27–57 s after the UI had exited. Probe and catalog work now
  run on bounded daemon threads; measured 0.68 s from `q` to process exit.
- **Doctor counts profile-materialized rows.** A profile with a `models` list
  contributes rows to the pool via `oauth_rows()`, but the OAuth checks only
  looked at file rows and reported "no row uses it (nothing breaks today)"
  while those rows were live. An expired token with no refresh path is now a
  FAIL naming how many model rows it breaks; a renewable one is a WARN (it
  refreshes on next use); an unsigned profile with pool rows warns instead of
  claiming it is unused.

### Tests

- The shim endpoint test's fake upstream now rejects a body without `model`,
  and the converter test asserts the field; three doctor tests pin the
  pool-aware severities.

## [1.9.5] — 2026-11-26

### Fixed

- **Docs matched the shipped surfaces.** README no longer claims `/v1/messages`
  returns 404 or that the shim is on the roadmap; the setup-help issue template
  no longer says Windows native is unsupported; `docs/development.md` expects the
  Anthropic shim to answer 200 with Anthropic content/`stop_reason`; the Windows
  install path, `.cmd` launcher and PowerShell uninstall are documented; the
  development doc lists the `install-smoke-windows` CI job.

### Changed

- **CI is release-aware and least-privilege.** The workflow now runs on `v*` tags
  and `workflow_dispatch` as well as `main` and PRs, declares `contents: read`,
  and cancels superseded runs per ref. README carries the CI badge.

## [1.9.4] — 2026-11-26

### Changed

- **Catalog learning is parallel and bounded.** `learn_catalogs()` now fetches
  distinct bases with the same 4-worker pool used by the probe, and one failing
  base is logged without stopping the rest. Measured 10 bases × 0.2 s:
  2.01 s → 0.6-0.8 s; a forced failure still learns the other 9.
- **The log rotates at 5 MB.** `MINIMALROUTER_LOG_MAX_BYTES` (default 5 MB;
  0 disables) renames the log to `.1` before the next append, so a 24/7 router
  cannot grow its log without bound. The dashboard's offset tracker already
  reseeds on rotation.
- Usage text now documents `MINIMALROUTER_MAX_WORKERS` and
  `MINIMALROUTER_LOG_MAX_BYTES` beside the existing row-concurrency and
  pre-rotation knobs.

## [1.9.3] — 2026-11-26

### Fixed

- **Accept backlog and worker cap.** The default `ThreadingHTTPServer` backlog is 5;
  a measured 100-concurrent burst produced 19 `ConnectionResetError`s while the
  server stayed alive. `_Srv` now uses `request_queue_size = 128` and a bounded
  worker pool (`MINIMALROUTER_MAX_WORKERS`, default 64; 0 = unlimited). Measured:
  100/100 and 200/200 OK, peak 66 threads.
- **Request-scoped OAuth snapshot.** `oauth_rows()` now reads `oauth.json` and
  `oauth-providers.json` once per request and passes the snapshots to every
  profile; API rows no longer trigger a profile lookup for headers. Measured one
  request with 5 profiles: `read_oauth` 6 → 1, `read_oauth_profiles` 2 → 1;
  25-profile p95 2.93 ms → 1.67 ms.
- **Dashboard idle CPU.** The animation timer moved from 0.25 s to 0.5 s (the
  wordmark still advances on alternate ticks). Measured 40-row motion-on idle CPU
  3.3% → 2.3%; timers remain flat at 2.

## [1.9.2] — 2026-11-26

### Fixed

- **Doctor knows the Windows launcher.** `_launcher_path()` resolves
  `~/.local/bin/minimalrouter.cmd` on Windows, the launcher parser accepts quoted
  `.cmd`/`python` forms, and the POSIX exec-bit check is skipped there with an OK
  line. The native install was healthy; doctor was reading a Unix-only path.
- **Windows CI exits on its own proof.** The job's last native command (doctor)
  returned 1 for Windows warnings and leaked that status after the smoke passed.
  An explicit `exit 0` closes the job on the real assertions.

## [1.9.1] — 2026-11-26

### Fixed

- **The bridge-asset gate is cross-platform.** The Windows installer's Git
  checkout converts line endings (CRLF), so the file is 3494 bytes there while
  the Unix copy is 3487. Both CI jobs now assert the semantic contract instead:
  the parsed JSON's `stablePrefix` is exactly 3014 characters. The asset itself
  was never the problem; the byte-size gate was.

## [1.9.0] — 2026-11-26

### Added

- **Anthropic `/v1/messages` shim.** Claude Code can use the same pool. The shim
  translates the Anthropic request (system blocks, text/image/tool_use/tool_result
  content, tools and tool_choice) to OpenAI Chat, runs the same row chain, and
  translates the response back (`tool_use` blocks, `stop_reason`, usage). Streaming
  clients get Anthropic SSE events (`message_start`, `content_block_*`,
  `message_delta`, `message_stop`). It is a protocol adapter, never a second router.
- **Native Windows installer.** `install.ps1` mirrors `install.sh`: fetch, seed rows,
  build the Textual venv, ship `bridges/zcode-identity.json`, write a `.cmd`
  launcher. CI runs it on `windows-latest` with a clean home.
- **systemd user unit.** `install.sh --systemd` writes
  `~/.config/systemd/user/minimalrouter.service` and reloads; it never enables the
  service. `docs/systemd.md` documents enable/status/logs/removal.
- **Provider-grouped dashboard.** Press `i` to toggle a grouped view: rows sort by
  provider and each group gets a header line above its first row. The flat view and
  every existing key remain unchanged.

### Changed

- README roadmap now carries only the ruled 2.0.0 presets and 2.5+ agent;
  `/v1/messages`, systemd and native Windows are shipped.

## [1.8.0] — 2026-11-26

### Added

- **Cooldown expiry.** A 429 row now records the upstream's `Retry-After` clock
  (`retry_at`, `retry_source`) and `classify_status()` returns `cooldown` only
  while that clock is live. The row re-enters the chain when it expires instead
  of staying deferred until some later success. Both `Retry-After` forms are
  parsed: integer seconds and the HTTP-date form.
- **Backoff with jitter.** A bare 429/5xx uses a portable `0.5 * 2^n` curve
  capped at 8 s plus 0-0.75 s jitter. A short server hint (0 < value <= 60 s) is
  obeyed plus jitter; a longer hint is ignored and the curve runs, so a hostile
  or buggy header cannot bench a row for a year.
- **Per-row in-flight cap.** `concurrency` on a row (or
  `MINIMALROUTER_ROW_CONCURRENCY`, default 1) serialises that row. A saturated
  row is queued up to `MINIMALROUTER_ROW_SLOT_TIMEOUT` (default 30 s); `0` means
  unlimited. This is the concurrency limit the README roadmap carried.
- **Generic single-flight OAuth refresh.** `oauth_access_token()` and
  `oauth_refresh()` now share a per-profile lock and double-check the token
  inside it, so eight concurrent 401s produce exactly one vendor refresh rather
  than a replay that revokes a rotating-token session. Omnirush keeps its own
  rotating-token lock.
- **OAuth token pre-rotation.** A background loop refreshes any profile whose
  token expires inside `MINIMALROUTER_PRE_ROTATE_SKEW` (default 300 s) every
  `MINIMALROUTER_PRE_ROTATE_INTERVAL` (default 300 s; `0` disables). Profiles
  with no expiry (plan JWTs) are skipped.
- **Weights/latency chain ordering.** Within the healthy group, rows with an
  explicit `weight` lead (higher first), then lower measured latency, with file
  order as the stable tie-break. The partition is still never a filter.

## [1.7.0] — 2026-11-26

### Added

- **`doctor` findings are machine-readable.** Every check now carries a stable
  `id`, a `category` (`A` safe deterministic, `B` network repair, `C` human hands,
  `D` your data, `E` nothing to fix), and a `fixable` flag. The display name is
  still there for humans; the id is the contract an external tool can depend on.
  `--json` also returns a `coverage` block.
- **Three coverage numbers, never conflated.** `doctor` prints:
  - **catalogue coverage** — auto-fixable checks / all checks (structural);
  - **observed coverage** — auto-fixable findings / all findings on this run;
  - **frequency-weighted coverage** — the same ratio across the local history
    ledger, with the sample size and date range printed. No history means `null`,
    never an invented percentage.
  `minimalrouter doctor --coverage` adds the per-category table.
- **Expanded safe repairs.** `doctor --fix` now also repairs a launcher missing
  its exec bit, a launcher pinned to bare `python3` when the dashboard venv
  exists, a missing dashboard module, a missing zcode bridge asset, and a
  `provider-registry.json` whose device-flow fields were stripped by the old
  `oauth add` clobber. Each repair is backed up before it writes, uses atomic
  writes, and is reported as `fix applied` or a WARN with a remedy. The boundary
  holds: `rows.json`, `oauth.json` and `dashboard.json` are never rewritten.
- **`minimalrouter fix`** is an alias for `doctor --fix`.
- **Local history ledger.** `~/.minimalrouter/doctor-history.jsonl` stores only
  `{ts, version, findings:[{id, level, fixable}]}` — no detail, no paths, no
  secrets — bounded to 100 runs. It is the only instrument that can produce a
  frequency-weighted number without pretending one install is a population.

### Fixed

- **`oauth add` no longer strips a preset's device-flow fields.** The registry
  entry is merged, not replaced: `authorize_url`, `token_url`, `poll_method`,
  `headers`, `token_body` and notes survive a re-add. This was the standing
  prerequisite for the 15-preset promise: 15 presets whose fields vanish on first
  re-add is worse than 6 that survive.

## [1.6.0] — 2026-11-26

### Added

- **Add a row from a base URL and a key alone.** `/api/add` no longer requires a
  model id: with none given, the base's own `/v1/models` is the candidate set and
  the set is saved behind ONE real completion — the test-before-save gate still
  decides, the verified id leads the chain, and the rest of the fetched ids ride in
  unprobed until the background probe reports each one. An explicit model id or a
  row name keeps the single-row behaviour. Auto-adds stop at `AUTO_ADD_CAP` (25) so
  one paste cannot flood the boot probe; the reply reports `advertised` vs `saved`.
- **A Responses-only gateway is detected, not configured.** Some upstreams disable
  `/v1/chat/completions` and serve only `/v1/responses`. `probe_auto()` reads the
  chat endpoint's own answer (400/404/405) as a PROTOCOL fact — never a provider
  name — retries the same model through the Responses transport, and when that is
  the attempt that passes, the saved row carries `api_mode: responses` so the
  client path uses the same transport from then on. When both fail, the error
  reported is the Responses-side verdict (`403 client_not_allowed`, `401`, quota),
  because that is the actionable one; the chat refusal is only the reason we moved.
- **A row can carry its own `user_agent`.** Client-gated gateways accept only
  recognised coding-client identities: the same request answers `403
  client_not_allowed` with a browser UA and 200 with a coding-client UA. Rows and
  `/api/add` accept `user_agent`, and the dashboard's add modal gained an optional
  UA field. The default stays the browser UA, unchanged for existing rows.
- **`minimalrouter update`.** Self-update from the public repo (`main`, the same
  ref `install.sh` uses). Prints installed vs published, parses the download's
  `__version__` and AST-checks it BEFORE replacing anything, backs the old files up
  beside the new ones, writes atomically (tmp + os.replace), and touches CODE ONLY
  — `rows.json`, OAuth profiles, tokens, `provider-registry.json` and board
  preferences are never rewritten. `--check` reports without writing; `--force`
  re-installs the published file over a same-or-newer local copy.

### Fixed

- **A `key_env` row's resolved secret is never persisted.** `read_rows()` injects
  the key from `~/.hermes/.env` so the rest of the engine sees a key like any other
  row — and `write_rows()` then wrote that resolved value back, copying every
  env-held secret into `rows.json` on the first disable toggle or reorder.
  `write_rows()` now drops `key` from rows that carry `key_env`; the env reference
  survives, the plaintext never lands.

## [1.5.0] — 2026-11-24

### Added

- **The pool now remembers what the last request taught it.** A four-account
  upstream measured on 2026-11-24 exposed the defect: `enabled_rows()` filtered
  only on `disabled` and the chain was walked in plain row order, so failover
  worked *within* a request — a row that threw was abandoned and the next tried —
  but nothing crossed over. The account that had just returned 429 stayed at the
  head of the chain and absorbed the next concurrent request too, so every
  request re-derived the same dead end. `order_chain()` is a stable partition at
  request time: rows the upstream has *declared* unusable (`cooldown` 429,
  `empty` 402, `gated` 403, `dead` streak) move behind the rest. It is a
  partition, never a filter — when every row is gated the order is unchanged and
  the caller still tries all of them, because a daily-allowance pool that is
  spent must wait for its reset, not answer 502. `stale` and `error` deliberately
  do not defer: those are uncertain, and an untried row is worth more than a
  deferred one.
- **A row can set its own `timeout`.** `TIMEOUT` was a single global, and for an
  upstream that is slow to *fail* — one that hangs instead of returning 429 when
  its session limit is hit — a global timeout is a per-row multiplier: four gated
  rows at 90 s is 360 s of silence before the caller learns anything. The row
  field wins over the global; rows without it keep the global default. The
  Responses-dialect path honours it too, so the fix covers both call paths.
- **An upstream's allowance meter survives the proxy.** Some upstreams expose
  remaining allowance *only* as response headers and ship no usage API at all, so
  a pool of such accounts could not see how much of today's quota was left — the
  one number the pool exists to manage. `x-quota-*`, `x-qos` and `retry-after` are
  read off the upstream response (success *and* 429, since the reset clock is the
  useful half of a rate-limit answer) and carried in row state, visible at
  `/api/state`. Non-numeric values stay strings; a header that is not a meter is
  never copied, so a `Set-Cookie` cannot leak into state. The value describes the
  LAST response: a call carrying none clears it rather than showing a stale
  number from a previous call.

### Notes

- No dashboard column was added for the meter. `provider` and `key_src` already
  crowd the row, and the geometry gate exists because a panel that reflows
  silently hides routes; that is a layout decision for the owner, not a
  side-effect of a state change.
- **This release is a subset of what the roadmap names 1.5.0.** Still open there:
  per-account pacing, jitter, and single-flight locks on the generic refresher
  (only omnirush holds one). The public commitments do not claim those yet.
- Verified: 211 unit tests OK (66 dashboard skips, textual absent locally; CI
  runs them with it present), `ruff check --select F` clean on engine, dashboard
  and tests. The 14 new tests fail 14/14 against the pre-fix v1.4.0 engine
  (`MR_TEST_ENGINE=`), including the end-to-end one, which reproduces the defect
  as `['a','b'] != ['b']` — request 2 restruck the spent account.

## [1.4.0] — 2026-11-23

### Added

- **Copy keys for the values the board clips.** A member asked in the BAI group
  how the long model ids are copied, because they all render as dots. The cause
  is layout: the MODEL cell is `clip(model, w["MODEL"])` and the SELECTED panel
  clips at 36 characters, so `openrouter/anthropic/claude-sonnet-5-5-thinking`
  shows as `openrouter/anthropic/claude-…`. Enabling mouse drag-selection alone
  would not fix it, because Textual's `get_selected_text()` returns the
  RENDERED string — selecting a long id copies the ellipsis, which is a string
  that does not work when pasted. So `y` copies the cursor row's **untruncated**
  model id from the data, `Y` the row name, `u` the base URL, and the toast
  prints the whole value so it is obvious whether the dots or the id landed on
  the clipboard. Drag-selection is switched on as well, for the rows that do fit.

  Clipboard goes through Textual's own `App.copy_to_clipboard()`, which emits
  OSC 52, so it works over SSH and not only in a local terminal. An empty field
  reports itself and leaves the clipboard untouched rather than copying nothing
  and claiming success.

  Drag-selection itself needed no enabling, and the first draft of this release
  was wrong about that: `Widget.ALLOW_SELECT` is already `True` in Textual 8.2.8
  and `allow_select` is a read-only property, so passing it to the constructor
  raises `TypeError` and assigning it to the screen silently no-ops. It was
  caught by the suite, not by inspection. The reason it cannot solve the
  complaint is measured, not assumed: `get_selected_text()` returns the rendered
  board text with the ellipsis intact, which is exactly the broken string the
  keys exist to avoid.

### Verification

The gate proves the defect is real before proving the fix: it asserts the id is
longer than the column, that the rendered cell carries an ellipsis, and that the
whole id is absent from the screen — so the key is not solving a problem that
does not exist. Also covered: cursor-following (copies the row under the cursor,
not row 0), no collision with the existing `space`/`T`/`e`/`d` marks, and no
crash on an empty pool.

## [1.3.3] — 2026-11-23

### Fixed

- **The board got slower the longer it stayed open.** `on_idle` created the poll
  and animation timers, and Textual fires `Idle` after *every* batch of messages,
  not once. Each cycle stacked another live pair: reassigning `self._poll_timer`
  drops the handle but never cancels the running timer. Measured against the live
  engine on a 140x42 board: **8 timers at boot, 28 at +5 s, 48 at +10 s, 86 at
  +20 s, 162 at +40 s**, with the row rebuild rate climbing **227 -> 456 -> 751
  -> 1353 rows/sec** and no plateau. `on_mount` created no timers at all, so the
  board also did not begin polling until the first idle landed.

  One defect, three symptoms that looked unrelated: the progressive slowdown
  while touching nothing, the lag on the first keypress (dozens of timers are
  already stacked by then), and `?` feeling slow. Timers are created exactly once
  in `on_mount`, guarded so a second call cannot stack a second pair; `on_idle`
  keeps only the idempotent tier convergence and a once-flagged border-title
  pass, and no longer polls.

  A permanent gate replaces the guesswork: `TestTimersAreCreatedOnce` samples the
  live timer registry and the poll count at two points in an idle run and
  requires both to be FLAT, plus a static assertion that `set_interval` and
  `self.poll()` appear nowhere inside `on_idle` and exactly twice inside
  `on_mount`. A board must not degrade with uptime.

- **`doctor` was invisible from the board.** The self-diagnostic command shipped
  in 1.3.0 as a shell verb and nothing in the terminal UI said it existed, so the
  instrument built to diagnose an install could not be found by the person using
  the install. It is named in the help overlay, in `usage()`, and in the README
  as the first move when the board misbehaves.

- **`doctor` now satisfies the two rules its governing spec states.** The skill's
  self-diagnostic section and `references/self-diagnostic-command.md` were written
  while this command was being built, and a gap audit against that catalogue found
  one divergence left: an OK finding carried remedy text, which breaks the
  invariant that a remedy line means "act here". The from-checkout launcher
  guidance moved into the detail and the invariant is asserted in both
  directions — so it cannot be satisfied by stripping every remedy from the tool.
  All 28 catalogue rows were re-checked against the implementation and every one
  is present.

## [1.3.2] — 2026-11-22

### Fixed

- **`doctor` reported an unused expired credential as a broken request.** Its own
  docstring defines severity — FAIL means a request will break — but the expiry
  branch fired FAIL whenever any stored token was past its `expires_at`, whether
  or not a row depended on it. The first real run on a live install printed
  `UNHEALTHY — 1 thing(s) will break requests` for an `inference` token that had
  been dead for four days while **zero** of the install's eight rows rode an
  OAuth profile: nothing could break. A diagnostic that cries wolf about hygiene
  trains the user to ignore every finding it produces, which is the exact failure
  the command exists to prevent.

  Expired and near-expiry tokens are now graded by dependency: FAIL only when a
  row references the profile, WARN when it does not, and a purely informational
  line when an unused token is merely expiring soon. The remedy text still names
  the right verb in each case — `minimalrouter refresh <id>` when a headless
  refresh path is stored, interactive `minimalrouter oauth <id>` when it is not.
  The law is now stated in the docstring and pinned by a structural test that
  rejects any FAIL without a request-breaking subject.

## [1.3.1] — 2026-11-22

### Fixed

- **The test suite was writing to the live log, and `doctor` then reported that
  noise as a real failure.** `probe_row()`, `api_disable()` and the OAuth
  translators call `log()` on their own code path, so any test that exercises
  them appends to `~/.minimalrouter/minimalrouter.log` no matter what the test
  class patches. Per-class isolation cannot cover an indirect write: the module
  global is reached from inside the engine function, not from the test.
  `test_probe_of_self_row_fails_honestly` left
  `FAIL m via self-row … 127.0.0.1:9322` lines in the real log, and the first
  `minimalrouter doctor` run printed that as its last log line — a diagnostic
  reporting the estate's own test noise is worse than no diagnostic, because it
  trains the user to distrust every finding.

  The log is now redirected once, at module import, into a session temp
  directory, so the live path is unavailable to the suite rather than opt-in.
  Verified by measurement rather than by reading the code: a full 122-test run
  leaves the real log byte-identical (mtime `07:13:06.164316945`, 828,185 bytes
  before and after). No engine test reads the log, so nothing lost a fixture.

## [1.3.0] — 2026-11-22

### Added

- **`minimalrouter doctor`** — self-diagnosis for the install a stranger just made. stdlib only, no Textual import, and it never issues an inference request, so it is safe to run against a wallet-backed pool: the only network reads are loopback `/api/state` and `/v1/models` when a server is already up.

  The installer's failure modes are silent, which is the gap this closes. A venv that cannot be built or a `pip install textual` that cannot reach the network leaves a working router with a plain curses board and no message anywhere saying why. Doctor checks each promise the installer makes and prints a one-line fix per finding: launcher pinned to a missing interpreter, launcher pinned to bare `python3` (curses lane), `~/.local/bin` off `PATH`, missing `bridges/zcode-identity.json` (the vendor answers 405 code 3012), a provider registry whose device-flow fields were lost to the `oauth add` rewrite, rows that can never serve, duplicate row names, a row pointing at the router's own port, an expired OAuth token with or without a headless renewal path, a saved theme that no longer exists, a stale pidfile, a port held by a foreign process, and secret files readable by the group.

  One finding is new knowledge, not a restatement: `load_env()` reads `~/.hermes/.env` and never merges `os.environ`, so a key the user `export`ed into his shell is invisible to the engine while looking perfectly set in every other tool. Doctor reports that row as a failure and says where the variable has to live.

  `--fix` applies only safe reversible repairs (stale pidfile, `chmod 600` on the two secret files). It never touches `rows.json`, `oauth.json` or `dashboard.json`: those hold the user's data and his live preferences, and a diagnostic that overwrites them creates a second incident. `--json` emits the same findings machine-readably for a heartbeat cron. Exit code is 1 when anything FAILs, 0 otherwise.

  Contribution taken from PR #1 (`akash-xzh`, closed 2026-11-19 with the approved note at comment `6989476775`), which proposed a `doctor` command; the implementation here is ours, written against this project's own recorded failure modes.

## [1.2.5] — 2026-11-22

### Fixed

- **Pressing `?` could kill the whole board.** The help modal popped itself
  through `app.pop_screen()` unconditionally. A key event queued behind a pop
  reached the already-removed screen while the stack was back to one entry,
  `pop_screen()` raised `ScreenStackError`, Textual rendered the traceback and
  the app exited. The same unguarded pop also re-delivered the OPENING
  keystroke to the new modal, which closed it before it could be read — help
  looked like it never opened at all. The modal now swallows the opening
  keystroke for 0.3s, dismisses through its own `ModalScreen.dismiss()`, and
  refuses to pop when it is no longer on the stack.
- **The context-window readout rendered broken digits.** The CW gauge is a
  24-column box with one column of padding on each side, so 22 columns of
  content, while `256K` in the pixel face is 23 columns wide —
  `overflow-x: hidden` sliced the last glyph mid-stroke. A clipped pixel digit
  reads as a broken number, not a long one. The gauges are 32 columns now, and
  every pixel readout (gauges and the eight POOL tiles alike) measures its own
  box and falls back to a single bold text line when the face does not fit, so
  no digit is ever cut. `1049K` is written `1M` for the same reason.

### Changed

- **Four key handlers stopped blocking the UI thread.** `r` made its OAuth
  refresh request synchronously on the board's own thread (30s timeout), and
  `p` / `P` / `v` called the full poll — a synchronous `/api/state` request
  plus a rebuild of every panel. A theme change needs no fresh server data, so
  those keys repaint from cache now and the 2s poll brings the state; `r`
  runs in a worker thread like `t` already did.
- **Cursor movement repaints two rows instead of twenty-one.** Every arrow
  press rebuilt the whole table through `repaint_rows()`.
- **Animation costs halved.** The tick is 0.25s rather than 0.15s and the
  wordmark shimmer advances on alternate ticks; the mast pulse, which carries
  the live/probing signal, still moves every tick. While rows are testing only
  the testing rows are repainted, not the table.
- **The column plan is cached** per frame width, density and tier — `row_line`
  recomputed the identical plan once per row, 21 times per repaint.
- **Batch test runs four rows in parallel** instead of summing every row's
  latency, which on slow free tiers read as a hung board.
- **`t` honours marks, and `T` finally means all.** Marked rows are the
  selection, so `t` tests them and falls back to the cursor row when nothing
  is marked; `T` tests every enabled row and ignores marks. Previously `t`
  ignored marks entirely, and `T` was documented as "all enabled" while
  `_targets()` returned the cursor row whenever no row was marked — so `T`
  tested one row and reported the toast as the whole pool. Disabled rows are
  excluded from any batch.
- The legend label `m=move` was wrong — the key toggles motion, not the
  cursor. It reads `m=motion` now.

## [1.2.4] — 2026-11-22

### Fixed

- **Table header and data columns did not line up** (found by capturing the
  rendered 1.2.3 grid and measuring token offsets). The header emits a 4-cell
  prefix (`" ✓▶ "`) while a data row emitted 3 (`mark + cursor + space`), so
  ROW/PROV/CLASS/MODEL all started **one character left** of their labels
  (header `ROW@4`, data `@3`). The latency cell diverged too: the header
  allocated `w['LAT']+5` while a row emits `spark(5) + " " + lat.rjust(w) + " "`
  = `w['LAT']+7`, so TPS/OK% drifted up to 5 cells from their headers.
- **Single source of truth for the gutter**: `row_prefix()` and the
  `LAT_SPARK`/`ROW_PREFIX` constants now build both the header line and every
  data row, so the two cannot disagree again. `spark()` defaults to the shared
  `LAT_SPARK` width.

### Added

- **Horizontal alignment assertion in the geometry gate**
  (`test_columns_line_up_under_their_labels`): left-justified columns must have
  their token start exactly under the header token; right-justified numeric
  columns share the header's cell right edge. The gate previously measured
  HEIGHTS only, which is why it certified a crooked table — a composition check
  that measures one axis is not a composition check.

## [1.2.3] — 2026-11-22

### Fixed

- **The board was geometrically broken at every terminal size** (Moon: "nicher
  dike blank keno eto? Baki shb kichu kothya? ... routes blank and selected er
  niche ar kichui nei! Pure black blank?!"). `.gauge` is a Textual `Vertical`,
  whose default height is `1fr`; inside `#selrow { height: auto }` it never
  resolved, so SELECTED expanded to fill the screen (measured: 40 rows on a
  42-row terminal). Total content then exceeded the frame, free space went
  NEGATIVE, and the route table's `1fr` collapsed to its minimum — border only.
  `rows_visible = 0/21` at every size from 80x24 to 200x60: an empty ROUTES box,
  a black void under the selected model, and EVENTS / toast / key legend pushed
  below the bottom edge, clipped and unreachable. The 1.2.0-1.2.2 board shipped
  in that state because 52 per-widget CONTENT assertions passed while nothing
  measured the rendered geometry.
- **Every panel height is pinned and only ROUTES is flexible** (`1fr` +
  `min-height`), so the route table takes the real slack and can never be
  starved. No container may use `height: auto` while holding a Vertical child.
- **Layout tier from the live screen height**, re-evaluated continuously. Bands
  (measured): micro < 32 rows (1-line wordmark, 1-line numbers, SELECTED kept,
  EVENTS dropped), compact 32-39, airy >= 40 (4-row wordmark, 3-row pixel stat
  face, both secondary panels). Previously the board had one fixed shape and
  simply lost panels on a short terminal.
- **Tier boundaries are graduated so a taller terminal never shows fewer
  routes.** The first cut of this fix used a 34-row boundary and produced a real
  inversion — a 30-row screen showed 4 routes while a 28-row screen showed 12,
  because the wider band kept both secondary panels. Measured monotonic within
  every band now.
- **The key legend is one line** (`t=test T=all spc=mark ...`); it was wrapping
  to 3-4 rows and stealing the table's height. The full reference is the `?`
  modal.
- **POOL became a borderless hero strip** — its 2-row border was costing the
  route table 9 visible rows on a 42-row terminal. The strip is pinned to exactly
  number-rows + label-row in every tier (airy 3+1, compact/micro/dense 1+1); no
  filler rows. Density and tier shrink only the digit face — labels stay BELOW
  the numbers in every tier, per Moon's layout law.
- **The tier is self-healing, not event-dependent.** It is re-decided on
  `on_idle` AND on every 2-second poll, repainting only on change. A one-shot
  decision in `on_mount` reads a not-yet-laid-out screen height, and `on_idle`
  can land late: measured flaky at 2-of-3 runs, where a 42-row terminal rendered
  the compact hero. The board now converges regardless of which event wins.

### Added

- **`?` opens the key reference as a MODAL overlay**, not an in-flow panel. An
  in-flow 13-row help cannot coexist with a non-scrolling frame — on a 26-row
  terminal it pushed the key legend below the bottom edge, reintroducing the very
  defect this release fixes. The modal owns its key events, so any key closes it
  and no app-level "help is open" guard is needed. Such a guard is actively
  harmful: the first attempt used one that never cleared, freezing the entire
  keyboard after the modal closed.

### Notes

- **The frame does not scroll.** `overflow-y: auto` makes a container size to its
  content, which breaks `fr` resolution (`1fr` stops meaning "share of the
  viewport"): with it on, EVENTS ballooned to 7 rows on a 24-row screen and sat
  below the bottom edge. Panels that do not fit DROP OUT instead of being pushed
  off-screen.
- SELECTED keeps all four content lines in the airy tier (name / provider ·
  class · model / endpoint · key / status · latency · ok%). No information was
  removed to make the layout fit — the panels that were stealing the space got
  pinned or dropped instead.
- New permanent CI gate: `TestDashboardGeometry` (10 tests) measures rendered
  REGIONS, not widget content — the table always has rows, no visible panel is
  off-screen, SELECTED and the gauges stay pinned, tier bands match the screen
  height, monotonicity within each band, the help modal never displaces the
  layout, and keys still work after the modal closes. Sabotage-verified against
  the 1.2.2 module: 33 composition failures, zero AttributeError, so the gate
  bites for the right reason.

## [1.2.2] — 2026-11-22

### Fixed

- **The POOL tiles now reconcile (Moon's "Where are the rest?" audit).** 1.2.1's
  BLOCKED tile counted only account gates (403/402), so a 21-row pool showing 11
  serving + 1 blocked left nine errored / rate-limited rows invisible in the
  tiles. The tile is renamed DOWN and counts every row that cannot serve right
  now (gated, empty, error, dead, cooldown, stale, parked): SERVING + DOWN +
  UNPROBED == ROWS. The granular per-row states (GATED/EMPTY/COOLDOWN/DEAD/
  STALE/OFF/ERROR) remain in the table's STATUS column — the tile is the
  aggregate, the table is the detail. The curses fallback strip uses the same
  DOWN aggregate. `/api/state` stats gain additive fields (`down`, `unknown`).

## [1.2.1] — 2026-11-21

Fixes to the 1.2.0 Mission Control overhaul, all found by capturing the rendered
board and reading it with fresh eyes before handing it over. PATCH bump — fixes
only, no contract change.

### Fixed

- **Table column order.** The header promised `CW · TREND+LAT · TPS · OK% ·
  STATUS`; the data rendered `CW · TPS · OK% · spark+LAT · STATUS`, so every
  column right of MODEL was misaligned. Data now follows the header order, and
  the spark+LAT block width matches the header cell exactly (5+1+LAT+1).
- **TPS column dead at boot.** `probe()` parsed `usage.completion_tokens` and
  threw it away, so the per-row EMA stayed zero until real client traffic.
  `probe()` now returns tokens (5-tuple), `probe_row`/`/api/test`/`/api/add`
  feed them to `record_state` — the column is live from the boot probe.
  `/api/test` gains a `tokens` field (additive).
- **CW column empty at boot.** Context windows were only learned by the manual
  `f` key / `POST /api/refetch`. The catalog read is now a shared
  `learn_catalogs()` that the boot sequence runs right after the row probes —
  the column fills itself on start. (`/api/refetch` uses the same function.)
- **PROV column garbage.** Numeric loopback hosts rendered `127` (the freebuff
  bridge row), OAuth labels clipped mid-word (`NOUS PORTA`), parenthetical
  labels leaked (`ZCODE (Z`). `prov_short()` now collapses labels to
  alphanumerics (`Nous Portal` -> NOUSPORTAL, `ZCode (Z.ai)` -> ZCODE),
  shortens domains to the first significant label, and falls back to the row
  name's first token for loopback hosts (`freebuff-bridge` -> FREEBUFF).

## [1.2.0] — 2026-11-21

The Mission Control overhaul. The client contract (one OpenAI-compatible endpoint, the
one-line install) is unchanged and every addition is backward-compatible — MINOR bump.

### Added

- **Mission Control v1.2 board.** Centered max-width frame (btop-class): hero zone
  (wordmark, URL bar, stat tiles) dead-center, data table left-flush inside.
  Wordmark shimmer + mast typewriter; `m` pauses every animation timer.
- **8 pixel-digit stat tiles** (5x5 block face, labels at 1/4 wordmark height):
  ROWS, MODELS, SERVING, BLOCKED, REQ/MIN, TOK/S (floor — streamed usage is not
  parsed), ERR%, UPTIME. Values flash on change.
- **Traffic ledger in the engine** (`REQLOG` + `note_req`): client requests through
  `/v1` only — dashboard and boot probes never inflate REQ/MIN or ERR%.
  `/api/state` now carries `stats`, `probe` progress and `version`.
- **Route table rebuilt:** `ROW · PROV · CLASS · MODEL · CW · LAT · TPS · OK% · STATUS`.
  The TREND-only column is gone; PROV derives from the OAuth label or the base host,
  TPS is a per-row tokens/sec EMA (only when the upstream reports usage), OK% is the
  last-10-outcomes ratio. Columns drop responsively on narrow terminals.
- **Richer status vocabulary:** `COOLDOWN` (429), `DEAD` (3+ consecutive failures),
  `STALE` (unverified-ok for 30+ min), `OFF` (parked). Account gates (403/402)
  outrank streak death.
- **Disabled rows.** `e` parks marked/cursor rows (persisted `disabled: true` on file
  rows, profile-level for OAuth rows); parked rows stay visible on the board but can
  never serve `/v1` — `enabled_rows()` gates `/v1/models`, `/health` counts and the
  routing chain. `POST /api/disable {name, disabled?}`.
- **Context windows (CW).** Resolution chain: per-row `context_length` override >
  what the upstream's `/v1/models` publishes (learned at boot and by `f`/`POST
  /api/refetch`) > a curated table of officially documented windows > `-`. The tool
  never guesses a number.
- **Background probes.** Every enabled row is probed at boot (bounded concurrency)
  and re-probed every `MINIMALROUTER_PROBE_INTERVAL` seconds (default 600; 0 = boot
  only). The board shows `probing n/N` in the mast until the pool warms — no more
  all-UNKNOWN boot screen. This is the roadmap's "background refresh" item.
- **Multi-row marks + batch actions.** `space` marks, `T` tests marked (all enabled
  if none), `e` parks/unparks marked, `d d` deletes with a 4s confirm arm, `R`
  refreshes every OAuth token, `f` re-fetches every catalog.
- **In-board add.** `a` opens a modal (base/key/model/name); Enter advances fields;
  the engine's test-before-save still gates the write.
- **SELECTED gauges.** Live TPS + CW rendered in the pixel face at half-wordmark
  height, auto-updating every poll; the model name is highlighted hardest, the
  provider lighter but still highlighted.
- **Events, fully.** Every log class (OK/FAIL/TEST/ADD/REMOVE/DISABLE/ENABLE/PROBE/
  OAUTH-REFRESH/CATALOG/boot) with per-class colors, a 300-line buffer, `Tab` focus +
  up/down scroll + `g`/`G` jumps.
- **14 themes** (midnight, ocean, ember, nous, claude, dracula, gruvbox, nord,
  tokyo, monokai, solarized, onedark, crtgreen, crtamber) — `p`/`P` cycle; the
  claude board is the warm-cream light theme. `dashboard.json` persists
  theme/density/motion.
- **Help overlay** (`?`) and boxed btop-class zones with titled borders.

### Changed

- `/health` and `/api/state` response shapes (additive fields only: `disabled`,
  `serving`, `blocked`, `stats`, `probe`, `version`, per-row `provider`/`cw`/
  `disabled`/`ok_pct`).

### Fixed

- **Self-referential base guard.** A row whose base resolves to the router's own
  listener made the router call itself in unbounded recursion (found live: a port
  collision with the freebuff bridge sidecar produced 18 nested `all rows failed`
  envelopes and flooded the traffic ledger). `_is_self_base` now refuses at the
  `upstream()` choke point before any socket opens — honest error, no recursion,
  and `/api/add` cannot save such a row (its probe fails first).
- **Flat latency history** renders a steady mid-line sparkline (`▄▄▄`) instead of a
  bottom bleed, in both the engine helper and the board.
- **The mast refreshes on every poll.** With motion off it previously froze at the
  pre-boot render (no version, no live dot).

## [1.1.0] — 2026-11-20

Everything since the 1.0.0 baseline. The client contract (one OpenAI-compatible endpoint,
`curl … | sh` install) is unchanged, so this is a MINOR bump.

### Added

- **Three connection classes — API, OAuth device-flow, Keyless.** The class is always
  *derived* from a row's real shape (`row_class()`), never read from a label, so a spoofed
  `class` field can't skip auth or borrow a token.
- **OAuth device-flow layer.** One-word provider connects: `minimalrouter oauth add` →
  type a name (a self-growing name→endpoint registry prefills the base URL) → approve in the
  browser. Curated endpoint overrides, 400/401/428-pending polling, rotating-refresh tokens,
  and no-expiry plan-JWT handling.
- **Native translators** for gateways that cannot be a plain row: `zcode` (Anthropic-Messages
  plan lane with a shipped identity asset) and `omnirush` (Responses-only, forced
  `stream:true`+`store:false`, version-policed client header). `freebuff` bridge-ready.
- **Mission Control dashboard.** Block-pixel two-tone wordmark, stat strip
  (rows/models/serving/blocked), dense table with per-row latency sparklines and status
  pills, selected-row detail, and a live event tail.
- **Textual true-color board** — 3 themes (`p`), density toggle (`v`), offline-tolerant
  polling, theme/density persisted to `dashboard.json`. Bundled by the installer in a
  dedicated venv; the stdlib **curses** board is the automatic fallback when Textual is
  absent or crashes. `MINIMALROUTER_TUI=auto|textual|curses` forces the mode.
- **Ordered fallback** across rows sharing a model id; the failure envelope now carries the
  upstream's own error body, not just an HTTP status.
- **CLI lifecycle verbs**: `stop` (verified-PID targeting, portable across Linux/macOS/WSL)
  and `refresh [id]` (force a token refresh; honest "no refresh token" for session/JWT
  providers, non-zero exit when a requested profile did not refresh).
- **Provider registry** (`provider-registry.json`) as a growing data file — kilocode,
  omnirush, opencode, inference.sh, Nous Portal, zcode — never a hardcoded table in code.
- **hermes-agent repo design system**, scaled to a single-file tool: README skeleton,
  SECURITY.md, CONTRIBUTING, `docs/` split (architecture / providers / development), CI
  (Python 3.11–3.14 + clean-HOME install-smoke + a dedicated dashboard job), YAML issue
  forms, PR template, CODEOWNERS, actions-only dependabot.
- **Versioning**: single `__version__` source, this CHANGELOG, semver git tags, GitHub releases.

### Changed

- The installer now **bundles the dashboard**: it creates `~/.minimalrouter/.venv`, installs
  Textual, and pins the launcher to that venv — so one install gives the beautiful board
  regardless of whichever `python3` is on the user's PATH. `--curses` opts out to a strict
  zero-dep install. (Previously the board was opt-in, which meant strangers got the plain
  curses board by default.)
- Bounded per-row latency history via a single `record_state` write path (JSON-safe list,
  not a deque) so `/api/state` can serialize it for the sparklines.
- Hardened the dashboard loader: it validates the entry point is callable and falls back
  quietly on an incomplete module, instead of logging a scary line into the dashboard.

### Fixed

- Audit defects **D1–D4, D7**: `state_for` carries `oauth_provider` (the TUI `r` key now
  refreshes OAuth rows, PTY-proven); `oauth add` URL-shape validation (clean cancel on
  garbage); zombie-aware `pid_alive` (`stop` clears the pidfile on an unreaped child);
  upstream error body in the failure envelope; dead constants removed.
- Portable `stop`: pid file + `/proc` verification, no `os.kill(pid, 0)` (which terminates
  on Windows), stale-file cleanup.
- The zcode identity asset ships in the installer, so a fresh install no longer earns
  405 `3012` from an empty identity.

### Removed

- **dl (Directionally Local)** preset + pool profile. Its free device tokens became
  client-gated (403 `dl_only`) — the token is valid but the client is refused, so routing
  through the router is impossible. The free models still work inside the dl CLI itself; a
  paid dl API key is the only router-side path back.

## [1.0.0] — 2026-11-13

Initial release. One OpenAI-compatible endpoint (`http://127.0.0.1:8790/v1`) over many
API-key rows, standard library only, single file, localhost only, no server auth, with a
curses terminal dashboard.
