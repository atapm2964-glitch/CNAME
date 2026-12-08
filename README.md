# Ata AI 8

Ata AI 8 is a Persian-first control room for an eight-role multi-agent orchestration platform. The repository currently contains a dependency-free web MVP shell that can be hosted on GitHub Pages or opened locally as a static site.

## What is implemented in the web MVP

- Free-first Liquid Glass control-room UI inspired by modern iOS glass surfaces, with responsive desktop, tablet and mobile layouts.
- Persian RTL interface with a working English/LTR toggle.
- Dashboard with Ata Supervisor, eight-agent topology, live monitor, quality score, budget and recent runs.
- AI Chat view with Team Mode and Independent Mode controls, agent selection, composer and explicit Preview-mode messaging.
- Agent Workspace with a visual Team Mode pipeline, event log, cycle guard language and a runnable UI simulation.
- Compare view with eight structured response summaries, quality scores, source warnings and report export.
- Model Center with provider cards and role-to-model routing table.
- Memory, Projects, Analytics and Settings views.
- Theme toggle, local UI preferences, local API endpoint setting, downloadable TXT/CSV exports and accessible keyboard focus states.
- No-paywall presentation with offline-first free mode, privacy messaging, editable memory controls and Persian/English parity.
- Liquid Glass visual system with translucent surfaces, animated aurora, specular highlights, frosted dialogs and touch-friendly controls.
- Upgraded observability layer with Run Health, latency-by-role telemetry, Agent Roster and per-agent structured-contract inspector.
- Command Center with `Ctrl/⌘ + K`, searchable navigation, quick preview execution, theme/language actions and keyboard selection.

## Run locally

```bash
python3 -m http.server 4173 --bind 0.0.0.0
```

Open <http://localhost:4173/>. The main entry point is `index.html`. The original AtaVision single-file experience is preserved in `AtaVision-88.0.0.9-Compact-Offline-Under25MB.html`.

## Important MVP boundary

The current `index.html` is a front-end control-plane prototype. It does **not** claim that the displayed sample metrics or sample responses came from live model APIs. The UI labels the preview state and keeps secrets out of the browser. Real execution belongs behind a FastAPI API Gateway and a provider adapter layer.

The intended next slice is:

1. FastAPI authentication, request IDs, rate limits and tenant isolation.
2. A provider-neutral model adapter contract with OpenAI, Gemini, Anthropic and DeepSeek adapters.
3. Persistent `workflow_runs`, `agent_runs`, `usage_logs` and `evaluations` records in PostgreSQL.
4. SSE/WebSocket events for the Live Agent Monitor.
5. Contract tests that verify structured agent output, retries, timeouts, cancellation and provider fallback.

## Output contract

Every agent run should eventually satisfy a contract like:

```json
{
  "run_id": "a8-run-01H...",
  "agent_id": "researcher",
  "status": "completed",
  "answer": "...",
  "sources": [],
  "confidence": 0.91,
  "warnings": [],
  "usage": {
    "input_tokens": 0,
    "output_tokens": 0,
    "estimated_cost_usd": 0
  }
}
```

`confidence` is a model-reported signal and must not be treated as a statistical probability of correctness. Quality, evidence and instruction alignment are evaluated separately.
