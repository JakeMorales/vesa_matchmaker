# Vesa Matchmaker

Lightweight matchmaking service prototype for Apex Legends custom games.

Goals
- Match teams of 3 players into balanced lobbies.
- Be agnostic to MMR provider (pluggable adapter).
- Integrate with existing Discord signup flow and `nhost` Postgres.

High-level components
- Discord Bot (existing): collects signups, notifies matchmaker via webhook.
- Matchmaker Service (this project): HTTP API + queue + batcher + MMR adapter.
- MMR Adapter: pluggable interface (mockable) to fetch/update player/team MMR.
- Persistence: reuse `nhost` Postgres for persistent records; Redis for ephemeral queueing.

Quickstart (prototype)
1. Choose stack: TypeScript (Node) or Python (FastAPI). We'll scaffold on request.
2. Run the service (once scaffolded) and configure `MATCHMAKER_WEBHOOK_SECRET`, Redis and Postgres connection strings.
3. Point the Discord bot webhook to `/webhook/signup`.

Files
- `endpoints.md` — detailed API and payload specs.

Next steps
- Implement API scaffold and queueing worker (prototype).
- Build the balancing batcher and simulation harness.
- Wire a mock MMR adapter and integration tests with the bot.

Questions
- Preferred implementation language: TypeScript (Node) or Python (FastAPI)?
