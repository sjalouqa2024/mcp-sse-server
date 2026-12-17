# Bearer-Authenticated MCP Server over SSE

A small Node.js demonstration of an MCP server exposed through Server-Sent Events (SSE), with bearer-token authentication protecting the MCP transport endpoints.

## Features

The server registers three example MCP tools:

| Tool | Input | Behavior |
|---|---|---|
| `echo` | `message: string` | Returns the supplied message |
| `add` | `a: number, b: number` | Returns the sum |
| `get_time` | none | Returns the current UTC timestamp |

It also exposes a basic `/health` endpoint for service health checks.

## Technology

- Node.js 20
- Express
- Model Context Protocol SDK
- SSE transport
- Zod input validation
- Docker

## Configuration

Set a strong, unique bearer token in the deployment environment. The server exits at startup if `BEARER_TOKEN` is missing; it does not provide a built-in default credential.

```bash
BEARER_TOKEN="replace-with-a-long-random-secret"
PORT=8080
```

Do not commit real tokens or paste them into source code, logs, screenshots, or issue reports.

## Run locally

```bash
npm install
BEARER_TOKEN="replace-with-a-long-random-secret" npm start
```

If your local package scripts do not define a start command, run:

```bash
BEARER_TOKEN="replace-with-a-long-random-secret" node server.js
```

The Docker image uses Node.js 20 and listens on port 8080. Configure `BEARER_TOKEN` in the container/runtime environment before starting it.

## Endpoint behavior

- `GET /sse` — opens an authenticated SSE connection.
- `POST /message?sessionId=...` — sends an authenticated MCP message for an active session.
- `GET /health` — returns a basic health response and is intentionally not protected by bearer authentication.

## Scope and limitations

This is a compact demonstration project, not a production-ready MCP hosting platform. It keeps active transports in process memory, so sessions are not shared across multiple instances and are lost when the process restarts. Add production-grade lifecycle handling, rate limiting, observability, deployment secrets management, and horizontal-scaling support before using a similar design in production.
