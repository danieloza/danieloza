# Daniel Danek

**AI Engineer | Agentic AI & Python Backend**

I build Python backends for AI agents. I focus on which tools an agent can call, what arguments it can pass and how to verify what actually ran.

[Portfolio in English](https://danieloza.github.io/daniel-danek-portfolio/en.html) · [Po polsku](https://danieloza.github.io/daniel-danek-portfolio/) · [LinkedIn](https://www.linkedin.com/in/daniel-danek-aa3853231/) · [Email](mailto:kontakt.danieldanek@gmail.com)

Based in Wrocław, Poland. I prefer fully remote roles and am open to hybrid B2B contracts.

## Engineering experience

- **Co-founder & CTO at DANIELOZA.AI.** I helped build a B2B platform for voicebots and chatbots. I also contributed to algorithm development.
- **Telecommunications.** I wrote low-level C++ code, worked on computer vision projects and optimized algorithms. I also built Telegram chatbots and wrote backend code.
- **Document processing on Azure.** I built Python and JavaScript components to validate PDF and Excel data and route exceptions for human review. I also helped with a client deployment, investigating the managed identity permissions AKS needed to pull images from Azure Container Registry.
- **Business automation.** I built a booking app for a local salon and Telegram bots for invoice capture and daily revenue reports. For other local businesses, I connect FastAPI services to external APIs and databases.

## Independent open-source projects

### [MCP Security Gateway](https://github.com/danieloza/mcp-security-gateway)

**[Explore Agent Lab](https://mcp-security-gateway-sandbox.onrender.com/dashboard#agent-lab)** · [v0.6.0](https://github.com/danieloza/mcp-security-gateway/releases/tag/v0.6.0) · [Engineering notes](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/docs/AGENT_ARTICLE.md) · [Run locally](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/docs/AGENT_LAB.md)

Can an agent open the wrong file without breaking a permission rule? In 48 synthetic document tasks, **one retry after a denial raised correct reads from 23 to 29** under the same directory permissions. Five wrong reads remained. All five files were inside the allowed directory.

I built a FastAPI gateway that checks each MCP call against the task’s allowed tools, arguments, expiry and call limit. The local lab runs LangGraph with Qwen 3.5 4B and captures OpenTelemetry traces. The public demo replays three recorded runs. Try *Missing document* to see both attempts denied.

- **[48-task evaluation](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/bench/task_holdout.md).** In a separate condition, the issuer already knew the exact file and limited access to it. One retry raised correct reads from 23 to 32, with zero wrong reads. Neither condition allowed a read outside its grant.
- **[MCPTox replay](https://github.com/danieloza/mcp-security-gateway#measured-on-mcptox).** On 22 held-out servers, per-tool rules reduced estimated attack success by a median 18.2% relative to the same gateway without the rules. The median benign-response block rate was 1.1%. [Method and results](https://dev.to/danieloza/i-replayed-29907-tool-poisoning-responses-through-my-mcp-gateway-twice-576e)
- **[TLS Migration Lab](https://github.com/danieloza/mcp-security-gateway/tree/v0.6.0/examples/tls_migration).** A second operator approves an exact change. An independent OpenSSL probe detects changes made directly on the proxy.

[Sandbox](https://mcp-security-gateway-sandbox.onrender.com/dashboard) · [Tool integrity write-up](https://dev.to/danieloza/your-mcp-server-can-change-its-tools-after-you-review-them-2kpm) · [Threat model](https://github.com/danieloza/mcp-security-gateway/blob/v0.6.0/docs/THREAT_MODEL.md) · [Release CI](https://github.com/danieloza/mcp-security-gateway/actions/runs/50283060553)

### [MeshKeep](https://github.com/danieloza/meshkeep)

A private, self-hostable AI workspace for small teams, running on Cloudflare Workers. Project-scoped conversations, explicit file context, role-based sharing, encrypted bring-your-own-provider keys, usage limits, an audit trail, and a revocable Windows folder-sync agent.

API tests against the built Worker and a migrated database · CI and secret scanning · one-click Deploy to Cloudflare · [product tour](https://github.com/danieloza/meshkeep#product-tour) · [v0.1.0](https://github.com/danieloza/meshkeep/releases/latest)

### [Regulated AI Agent Platform](https://github.com/danieloza/regulated-ai-agent-platform)

I built a FastAPI service that retrieves documents, cites its sources and checks permissions before using tools. Sensitive actions require human approval. The repository includes Docker Compose and Kubernetes manifests.

Prompt-injection and secret-exfiltration evals enforced by pytest in CI · supply-chain workflow · [video walkthrough](https://danieloza.github.io/regulated-ai-agent-platform/media/regulated-ai-workflow-explainer.mp4)

## More Python work

- [Danex RAG Service](https://github.com/danieloza/danex-rag-service) combines lexical, semantic and SQL retrieval. It serves the gateway sandbox as an MCP server.
- [AGIP](https://github.com/danieloza/agentic-governance-intelligence-platform) brings together earlier experiments in agent governance. Its [project history](https://github.com/danieloza/agentic-governance-intelligence-platform#lineage) traces how the prototypes evolved.

## Tools I use

- **Backend** · Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, Redis, pytest
- **AI agents** · LangGraph, MCP, RAG, Azure OpenAI, Azure AI Search
- **Deployment and observability** · Docker, Azure Kubernetes Service, Azure Container Registry, GitHub Actions, OpenTelemetry
