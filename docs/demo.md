# Shipyard Agent Demo

This demo proves the main orchestration loop without relying on hidden UI steps.

## Prerequisites

```bash
pnpm install
cp .env.example .env
```

Set `OPENAI_API_KEY` in `.env` for a real agent run. Optional:

```bash
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=...
LANGCHAIN_PROJECT=shipyard
SHIPYARD_TRACE_PUBLIC=true
```

## Start The Server

```bash
pnpm dev
```

Expected health response:

```bash
curl http://localhost:4200/api/health
```

```json
{
  "status": "ok"
}
```

## Run A Small Agent Task

Use a disposable target repo through `SHIPYARD_WORK_DIR` when testing edits.

```bash
curl -X POST http://localhost:4200/api/run \
  -H "Content-Type: application/json" \
  -d '{
    "instruction": "Inspect the README and add one short documentation-only clarification. Run the smallest verification that fits."
  }'
```

Expected submit response:

```json
{
  "runId": "9b5c..."
}
```

Inspect state:

```bash
curl http://localhost:4200/api/runs/<run-id>
```

Expected final fields:

```json
{
  "id": "<run-id>",
  "phase": "done",
  "steps": [
    { "status": "done" }
  ],
  "verificationResult": {
    "passed": true,
    "newErrorCount": 0
  },
  "traceUrl": "https://smith.langchain.com/..."
}
```

## What To Watch

- `phase`: should move through planning, executing or coordinating, verifying, reviewing, then done.
- `steps`: planner output should become concrete file-scoped work.
- `toolCallHistory`: should show bounded file/search/bash tool usage.
- `verificationResult.newErrorCount`: should stay at `0` for successful edits.
- `traceUrl`: appears when LangSmith tracing is enabled.

## Dashboard Demo

Open:

```bash
open http://localhost:4200/dashboard
```

Submit the same instruction. The live feed should show planner exploration, tool activity, file edits, verification, and final review state over WebSocket.

## Benchmark Demo

For repeatable rebuild/eval evidence, place instruction files under `instructions/` and run:

```bash
./scripts/bench.sh 01-strict-typescript
pnpm exec tsx scripts/render-benchmarks.ts
pnpm exec tsx scripts/render-issues.ts
```

The rendered proof surfaces are:

- `docs/benchmarks.md`
- `docs/issues.md`

## Safety Notes

- Use a disposable `SHIPYARD_WORK_DIR` for demos that edit files.
- Keep `SHIPYARD_TRACE_PUBLIC=false` for sensitive repos.
- Set `SHIPYARD_API_KEY` before exposing the server beyond localhost.
- For remote multi-user deployments, add full CSRF tokens as described in `docs/SECURITY.md`.
