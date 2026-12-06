# Daniel Danek

Python/FastAPI engineer. I build the control layer around AI agents: which tools an agent may call, what a human approved, and what evidence is left afterwards.

**Open to:** AI Engineer and Python backend roles · Wrocław or remote · English and Polish

[Portfolio](https://danieloza.github.io/daniel-danek-portfolio/) · [LinkedIn](https://www.linkedin.com/in/daniel-danek-aa3853231/) · [Email](mailto:kontakt.danieldanek@gmail.com)

## Start here

### [MCP Security Gateway](https://github.com/danieloza/mcp-security-gateway)

A gateway between AI agents and MCP servers. It pins reviewed tool manifests, blocks a tool whose description changes after review, withholds tool output written to steer the agent, binds human approval to the exact payload, and acts as an OAuth 2.1 resource server.

[TLS Migration Lab](https://github.com/danieloza/mcp-security-gateway/tree/3dba27e79a78b803b9617888e0ece5a905755e4b/examples/tls_migration) shows a local AI agent requesting a hybrid TLS rollout. A separate checker approves the exact change, the gateway blocks a downgrade request, and an independent OpenSSL probe detects a change made directly on the test proxy.

[Measured on MCPTox](https://github.com/danieloza/mcp-security-gateway#measured-on-mcptox) by replaying recorded responses from 27 model runs. Screening quarantined 49.1% of poisoned tools and 0 of 362 legitimate tools on clean servers. On 22 held-out servers, per-tool rules reduced the estimated attack success rate by a median 18.2% relative to the same gateway without those rules. The median benign-response block rate was 1.1%.

314 tests, plus 294 in the benchmark harness · guards checked by mutation testing · tested against a deliberately malicious MCP server · [live sandbox](https://mcp-security-gateway-sandbox.onrender.com/dashboard) · [write-up](https://dev.to/danieloza/your-mcp-server-can-change-its-tools-after-you-review-them-2kpm) · [MCPTox write-up](https://dev.to/danieloza/i-replayed-29907-tool-poisoning-responses-through-my-mcp-gateway-twice-576e) · [v0.5.0](https://github.com/danieloza/mcp-security-gateway/releases/tag/v0.5.0)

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
`MCP` `OAuth 2.1` `RAG` `FAISS` `LangGraph`
`TypeScript` `React` `Cloudflare Workers` `D1` `R2`
