# tokenomix

Tokenomix is a local dashboard for token usage and estimated costs from coding
assistants. It reads JSONL logs from Claude Code, OpenAI Codex, and local model
runtimes. The server indexes usage and serves the dashboard over localhost.

![Tokenomix local telemetry flow: Claude Code, OpenAI Codex, and local runtime JSONL logs feed the localhost Hono API and watcher on port 3001, sharing Zod schemas and pricing contracts with the React dashboard on port 3000](docs/assets/architecture.png)

## Layout

```text
tokenomix/
├── apps/
│   ├── server/          # Hono API, JSONL parser, watcher, aggregation tests
│   └── web/             # Vite/React dashboard
├── packages/
│   └── shared/          # shared Zod schemas, types, and pricing logic
├── docs/adr/            # architecture decisions
├── package.json         # pnpm workspace root
└── pnpm-lock.yaml
```

## Requirements

- Node.js 22+
- pnpm 10.33.0

The commands below use Corepack to run the pnpm version pinned in
[package.json](package.json). If Corepack is unavailable, replace
`corepack pnpm@10.33.0` with `npx pnpm@10.33.0`.

## Quick start

```bash
corepack pnpm@10.33.0 install --frozen-lockfile
corepack pnpm@10.33.0 dev
```

The dashboard and API use these addresses and log paths by default.

- Web dashboard: `http://127.0.0.1:3000`
- API server: `http://127.0.0.1:3001`
- Data sources:
  - Claude Code: `~/.claude/projects/**/*.jsonl`
  - OpenAI Codex: `~/.codex/sessions/**/*.jsonl` and `~/.codex/archived_sessions/**/*.jsonl`
  - Local models: `~/.tokenomix/local-models/**/*.jsonl`

Set `PORT_BASE` to move both ports. The web server uses `PORT_BASE`; the API
server uses `PORT_BASE + 1`.

```bash
PORT_BASE=4100 corepack pnpm@10.33.0 dev
```

## Commands

```bash
corepack pnpm@10.33.0 dev          # server + web with HMR
corepack pnpm@10.33.0 build        # build all packages/apps
corepack pnpm@10.33.0 typecheck    # TypeScript validation
corepack pnpm@10.33.0 lint         # Biome
corepack pnpm@10.33.0 test         # Vitest
corepack pnpm@10.33.0 start        # server only, built output
corepack pnpm@10.33.0 start:full   # server + Vite preview
corepack pnpm@10.33.0 verify:pricing # official Anthropic + OpenAI/Codex pricing checks
```

## Stack

| Layer | Technology |
| --- | --- |
| Package manager | pnpm 10.33.0 |
| Server runtime | Node 22, Hono |
| Web bundler | Vite 8 |
| UI | React 19, TanStack Router, TanStack Query |
| Charting | Apache ECharts 6 |
| Styling | Tailwind CSS 4 |
| Shared contracts | Zod 4 schemas and TypeScript types |
| Lint/format | Biome 2 |
| Tests | Vitest 4 |

## Cost estimates

Tokenomix estimates Claude Code costs using the Anthropic prices in the
[pricing catalog](packages/shared/src/pricing.ts). It estimates OpenAI Codex
costs using the OpenAI API prices and Codex rate card in the same catalog.
The pricing audit lists model IDs it cannot price. Their tokens still count
toward usage. For supported models with long-context pricing, the catalog
defines the input threshold.

Codex estimates use standard-speed rates. The local logs lack a per-turn
service-tier marker, so Tokenomix cannot apply Fast mode rates. The logs also
lack the billing mode needed to price web search separately. The dashboard
counts web search calls as tool activity.

For local models, the main cost field estimates what the recorded usage would
cost at Claude Sonnet rates. Each row also includes a GPT-5.5 estimate for
comparison. These estimates omit hardware, power, and operator time.

See the [pilot readiness notes](docs/pilot-readiness.md) for provider caveats,
local evaluation checks, and local-model adapter examples.

## Ask AI provider mode

The selected provider mode determines which command Ask AI runs.

- `Claude Code` and `All providers` use the local Claude Code subprocess runner.
- `OpenAI Codex` uses `codex exec --json` through the local Codex CLI.
- `Local Models` hides Ask AI. Local usage appears in the dashboard, the full
  report, and totals for all providers.

Set these variables to override the Codex command, model, or timeout.

```bash
TOKENOMIX_CODEX_COMMAND=/Users/me/.codex/bin/codex
TOKENOMIX_CODEX_CHAT_MODEL=gpt-5.5
TOKENOMIX_CODEX_CHAT_TIMEOUT_MS=60000
corepack pnpm@10.33.0 dev
```

`TOKENOMIX_CODEX_COMMAND` accepts an absolute path or a command name. If it is
unset, the server looks for Codex in `Codex.app`, common install paths, and
`PATH`. If `TOKENOMIX_CODEX_CHAT_MODEL` is unset, Codex uses its configured
model. The server waits up to 60&nbsp;seconds by default.

## Custom pricing

Set the provider, region, and endpoint scope for Amazon Bedrock pricing.

```bash
TOKENOMIX_PRICING_PROVIDER=aws_bedrock
TOKENOMIX_BEDROCK_REGION=us-east-1
TOKENOMIX_BEDROCK_ENDPOINT_SCOPE=geographic_cross_region
corepack pnpm@10.33.0 dev
```

Use `internal_gateway` to read externally rated totals from the JSONL records.

```bash
TOKENOMIX_PRICING_PROVIDER=internal_gateway
TOKENOMIX_BEDROCK_REGION=us-east-1
corepack pnpm@10.33.0 dev
```

If the usage record lacks rated fields, Tokenomix estimates the cost. Recognized top-level micro-USD fields include
`costUsdMicros`, `cost_usd_micros`, `gatewayCostUsdMicros`,
`internalCostUsdMicros`, and `chargebackCostUsdMicros`. Recognized USD fields
include `costUsd`, `cost_usd`, `gatewayCostUsd`, `internalCostUsd`, and
`chargebackCostUsd`.

## Recommendation chat

In the Recommendations tab, ask questions about indexed usage. Tokenomix runs
the local Claude Code command with its existing configuration.

Set these variables to override the Claude Code defaults.

```bash
TOKENOMIX_CLAUDE_COMMAND=/Users/me/.local/bin/claude
TOKENOMIX_CLAUDE_CHAT_MODEL=sonnet
TOKENOMIX_CLAUDE_CHAT_MAX_BUDGET_USD=0.15
TOKENOMIX_CLAUDE_CHAT_TIMEOUT_MS=60000
TOKENOMIX_CLAUDE_CHAT_EFFORT=low
TOKENOMIX_CLAUDE_CHAT_BARE=0
corepack pnpm@10.33.0 dev
```

The chat route runs Claude Code in print mode with tools disabled and limits
the number of turns and cost. Streamed chat uses the usage index for context.
The first turn gets overall usage, and follow-up turns get relevant project,
session, and turn data. Follow-up turns resume the same Claude Code session
until the server stops.

`TOKENOMIX_CLAUDE_CHAT_EFFORT` is optional and accepts Claude Code effort
levels such as `low`, `medium`, or `high`. `TOKENOMIX_CLAUDE_CHAT_BARE=1`
enables Claude Code bare mode. By default, the server uses normal startup to
preserve Claude Code authentication and settings.

## API routes

| Route | Description |
| --- | --- |
| `GET /api/metrics?since=7d\|30d\|all&project=...` | Aggregated totals, series, model/project/tool breakdowns |
| `GET /api/recommendations/chat/status` | Local Claude Code availability for recommendation chat |
| `POST /api/recommendations/chat` | Read-only recommendation chat backed by local Claude Code |
| `POST /api/recommendations/chat/stream` | SSE recommendation chat with server-lifetime Claude Code session context |
| `GET /api/sessions?since=...&project=...&limit=...` | Per-session breakdown sorted by cost |
| `GET /api/sessions/active?windowMs=...&limit=...` | Sessions active within a recent time window, sorted by last activity (default window 5 min, max 24 h; default limit 10, max 100) |
| `GET /api/sessions/:id` | Full detail for a single session: header totals, all-tool breakdown, per-turn rows |
| `GET /api/turns?since=...&limit=...&project=...` | Top expensive turns, default 10 and max 50 |
| `GET /api/health` | Readiness and index statistics |
| `GET /api/events` | SSE stream for file-watch updates |

## Dashboard pages

| Route | Description |
| --- | --- |
| `/` | Overview of costs, usage, activity by day, and usage by model |
| `/report` | Full session list with project name, top tools, and pagination |
| `/report/$sessionId` | Session detail with Overview, Tools, and Turns tabs |

## Active sessions panel

On large viewports, the active sessions panel polls `GET /api/sessions/active`.
The collapsed panel shows the active session count. Expand it to see each
session’s project, ID, last activity, estimated cost, turns, and tokens. Each
row links to the session detail page. The panel shows an error if the request
fails.

## Indexing

- The startup scan and file watcher index Claude Code, Codex, and local-model
  JSONL sources.
- Usage rows deduplicate by `(requestId, message.id)` when both identifiers are
  present for Claude Code. Codex rows deduplicate by session, timestamp, and
  cumulative token total. Local-model rows deduplicate by session, timestamp,
  model ID, and token totals.
- Daily and weekly totals use system-local time.
- The index stores usage and tool metadata. See the
  [tool event and file metadata policy](docs/adr/0002-tool-event-ingestion-and-files-touched-policy.md).

## Local model logs

Tokenomix reads one usage record per line from
`~/.tokenomix/local-models/**/*.jsonl`. It recognizes these formats.

- a normalized Tokenomix usage record with `timestamp`, `runtime`, `session_id`,
  `cwd`, `model`, `usage.input_tokens`, and `usage.output_tokens`.
- a final Ollama response chunk with `created_at`, `model`,
  `prompt_eval_count`, `eval_count`, and nanosecond duration fields.
- an LM Studio response with `model`, `stats.input_tokens`,
  `stats.total_output_tokens`, `stats.tokens_per_second`, and
  `stats.time_to_first_token_seconds`.
- an OpenAI-compatible response with numeric `created`, `model`, and
  `usage.prompt_tokens` / `usage.completion_tokens`. Tokenomix reads
  `usage.prompt_tokens_details.cached_tokens` when the record includes it.
- an OpenCode-style `step_finish` JSONL event when the line includes a model ID
  plus `part.tokens.input` and `part.tokens.output`.

Optional normalized fields include `cached_input_tokens`, `duration_ms`,
`time_to_first_token_ms`, `prompt_eval_duration_ms`, `eval_duration_ms`,
`load_duration_ms`, `tokens_per_second`, `tool_uses`, and `tool_errors`.

The index requires usage counts from the runtime.

## File watcher

| Variable | Default | Effect |
| --- | --- | --- |
| `TOKENOMIX_WATCHER_FSEVENTS` | unset | The watcher polls every second by default. Set this variable to `1` to use native file events, such as FSEvents on macOS or inotify on Linux. On macOS, prefer polling for long-running processes because FSEvents can miss changes. |

## Admin endpoints

| Endpoint | Description |
| --- | --- |
| `POST /api/admin/rescan` | Forces an immediate mtime-based rescan of all known JSONL files without restarting the server. Requires `X-Tokenomix-Local-Action: 1` and returns `{ ok: true, ts: <unix-ms> }`. |

The server binds to `127.0.0.1` only. State-changing local endpoints require `X-Tokenomix-Local-Action: 1` so blind cross-site localhost POSTs cannot trigger local actions.

Run a rescan with the local action header.

```bash
curl -X POST -H 'X-Tokenomix-Local-Action: 1' http://localhost:3001/api/admin/rescan
```

The port may differ if `PORT_BASE` is set; the API server always runs on `PORT_BASE + 1`.

## License

[MIT License](LICENSE).
