# Agents Platform

Common Agent SDK and Gateway foundation for independently deployed business agents.

## What is included

- `agents_platform_sdk`: protocol models, runtime abstractions, and a FastAPI router for Agent services.
- `agent_gateway`: registry, JWT/RBAC checks, routing, sync invoke, SSE streaming, cancel, run records, and audit records.
- `examples/planner_agent`: sample planner Agent that delegates to `worker-agent` through the Gateway when configured with a token.
- `examples/worker_agent`: sample worker Agent.

Deep Agents and LangGraph are modeled as the default runtime direction. The SDK includes adapters, but the examples use deterministic local logic so the platform can be tested without model credentials.

## Install

Requires Python 3.11 or newer.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .[dev]
```

Install runtime extras when you are ready to build model-backed agents:

```powershell
pip install -e .[runtime,dev]
```

## Run

Start infrastructure:

```powershell
docker compose up -d postgres redis
```

Start the services:

```powershell
uvicorn agent_gateway.main:app --host 0.0.0.0 --port 8000
uvicorn examples.worker_agent.main:app --host 0.0.0.0 --port 8011
```

Create a development JWT, then start Planner with that token so it can call Worker through the Gateway:

```powershell
$token = python -c "import jwt; print(jwt.encode({'sub':'u1','tenant_id':'t1','scopes':['agent:invoke','gateway:register']}, 'dev-secret', algorithm='HS256'))"
$env:PLANNER_GATEWAY_TOKEN = $token
uvicorn examples.planner_agent.main:app --host 0.0.0.0 --port 8010
```

You can also create a token separately:

```powershell
python -c "import jwt; print(jwt.encode({'sub':'u1','tenant_id':'t1','scopes':['agent:invoke','gateway:register']}, 'dev-secret', algorithm='HS256'))"
```

Invoke through the Gateway:

```powershell
$token = "<jwt>"
Invoke-RestMethod `
  -Method Post `
  -Uri http://localhost:8000/v1/agents/worker-agent/invoke `
  -Headers @{ Authorization = "Bearer $token" } `
  -ContentType application/json `
  -Body '{"session_id":"s1","trace_id":"t1","payload":{"task":"demo"}}'
```

## Persistence note

The v1 code exposes the storage boundaries from the plan. In-memory state is used by default for local development and tests. Set `AGENT_GATEWAY_POSTGRES_DSN` and `AGENT_GATEWAY_REDIS_URL` to enable the Postgres/Redis-backed Gateway state.
