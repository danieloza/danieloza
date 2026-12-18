# Daniel Danek

I build Python and FastAPI services for AI agents. I focus on which data an agent can access, when a person needs to approve a call, and how to verify what actually ran.

**Open to:** AI Engineer and Python backend roles · Wrocław or remote · English and Polish

[Portfolio](https://danieloza.github.io/daniel-danek-portfolio/) · [LinkedIn](https://www.linkedin.com/in/daniel-danek-aa3853231/) · [Email](mailto:kontakt.danieldanek@gmail.com)

## Start here

### [MCP Security Gateway](https://github.com/danieloza/mcp-security-gateway)

**[Explore Agent Lab](https://mcp-security-gateway-sandbox.onrender.com/dashboard#agent-lab)** · [v0.6.0](https://github.com/danieloza/mcp-security-gateway/releases/tag/v0.6.0) · [Engineering notes](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/docs/AGENT_ARTICLE.md) · [Run locally](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/docs/AGENT_LAB.md)

An agent asked to fetch an invoice picks a payment confirmation. In the interactive recording, the gateway rejects the path, the agent corrects its choice, and the document store receives one read. Switch to *Missing document* to see both attempts denied.

I built the FastAPI gateway to check each MCP call against a task's tool, arguments, expiry and call limit. The local lab runs LangGraph with Qwen 3.5 4B and captures OpenTelemetry spans. The public demo replays three recorded runs using synthetic documents.

- **[48 new document tasks](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/bench/task_holdout.md).** With directory access, one correction raised correct reads from 23 to 29. Five wrong reads remained inside the allowed directory. When the issuer already knew the exact file, correct reads rose from 23 to 32 with zero wrong reads. Neither condition allowed a read outside its grant.
- **[MCPTox replay](https://github.com/danieloza/mcp-security-gateway#measured-on-mcptox).** On 22 held-out servers, per-tool rules reduced estimated attack success by a median 18.2% relative to the same gateway without the rules. The median benign-response block rate was 1.1%. [Method and results](https://dev.to/danieloza/i-replayed-29907-tool-poisoning-responses-through-my-mcp-gateway-twice-576e)
- **[TLS Migration Lab](https://github.com/danieloza/mcp-security-gateway/tree/v0.6.0/examples/tls_migration).** A second operator approves an exact change. An independent OpenSSL probe detects changes made directly on the proxy.

[Sandbox](https://mcp-security-gateway-sandbox.onrender.com/dashboard) · [Tool integrity write-up](https://dev.to/danieloza/your-mcp-server-can-change-its-tools-after-you-review-them-2kpm) · [Threat model](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/docs/THREAT_MODEL.md) · [Release CI](https://github.com/danieloza/mcp-security-gateway/actions/runs/50283060553)

### [MeshKeep](https://github.com/danieloza/meshkeep)

A private, self-hostable AI workspace for small teams, running on Cloudflare Workers. Project-scoped conversations, explicit file context, role-based sharing, encrypted bring-your-own-provider keys, usage limits, an audit trail, and a revocable Windows folder-sync agent.

API tests against the built Worker and a migrated database · CI and secret scanning · one-click Deploy to Cloudflare · [product tour](https://github.com/danieloza/meshkeep#product-tour) · [v0.1.0](https://github.com/danieloza/meshkeep/releases/latest)

### [Regulated AI Agent Platform](https://github.com/danieloza/regulated-ai-agent-platform)

An AI assistant backend designed around regulated-environment constraints: source-bound RAG with citations, scoped tools, policy checks, human approvals, audit export, and Redis rate limits, with Docker Compose and Kubernetes manifests.

Prompt-injection and secret-exfiltration evals enforced by pytest in CI · supply-chain workflow · [video walkthrough](https://danieloza.github.io/regulated-ai-agent-platform/media/regulated-ai-workflow-explainer.mp4)

## Also here

- [Danex RAG Service](https://github.com/danieloza/danex-rag-service): hybrid retrieval API (lexical, semantic, and SQL-backed answers). It runs as the real MCP server behind the gateway's live sandbox.
- [AGIP](https://github.com/danieloza/agentic-governance-intelligence-platform): an earlier, broader agent-governance platform. Its [lineage](https://github.com/danieloza/agentic-governance-intelligence-platform#lineage) shows how the smaller prototypes from March to May 2026 fed into it.

## Outside open source

I build and maintain backend and automation systems for small local service businesses, used in their daily operations: appointments, invoices, daily revenue, reports, Telegram-based operations, CSV and PDF exports, backups, and OCR-assisted document handling. The code is private; I am happy to walk through the architecture in an interview.

## Stack

`Python` `FastAPI` `SQLAlchemy` `PostgreSQL` `SQLite` `Redis` `Pytest` `Docker`
`MCP` `OAuth 2.1` `RAG` `FAISS` `LangGraph` `OpenTelemetry`
`TypeScript` `React` `Cloudflare Workers` `D1` `R2`
