# Mahmoud Elaskare

Software engineer, 9 years in enterprise integration and distributed systems, focused on AI for the last three.
In production: a RAG assistant with about 35% ticket deflection, MCP gateways, and a Kafka-based LLM inference pipeline.
Now building model serving at the edge.

![AI platform stack: edge inference serving, agents and tool protocols, retrieval and evaluation, on nine years of enterprise integration](assets/stack.svg)

## Flagship projects

- **[EDGE-LLM](https://github.com/madosh/EDGE-LLM)**: Go control plane and Rust edge agents that deploy and serve models through LiteRT-LM or Ollama. Per-device mTLS identity, canary rollout and rollback. Load test: 1,000 agents, each with its own certificate, 0 errors, heartbeat p50 11 ms; one deployment reached all of them in 10.7 s.
- **[ai-integration-sandbox](https://github.com/madosh/ai-integration-sandbox)**: offline-first AI integration platform. Hybrid RAG (BM25 + dense + fusion + rerank), MCP server, A2A endpoint, human-in-the-loop approval gate, evals that gate CI. Runs with zero API keys.
- **[toolbench-x](https://github.com/madosh/toolbench-x)**: reproducible benchmark of UTCP vs MCP as tool-calling transports, on one machine, over simulated networks and over real HTTPS between regions, with all raw data.
- **[query-adaptive-hybrid-search](https://github.com/madosh/query-adaptive-hybrid-search)**: unofficial PyTorch implementation of Query-Adaptive Hybrid Search (Posokhov et al., 2026). Per-query BM25/dense fusion weights, evaluated on MLDR and MIRACL.
- **[MCP-ITSM](https://github.com/madosh/MCP-ITSM)**: MCP server (spec 2025-11-25) that puts one ticket interface in front of several ITSM systems: 7 tools with read-only/destructive safety annotations, 4 resources, 3 prompts. Live ServiceNow adapter; Jira, Zendesk, Ivanti and Cherwell run on a mock store. Express bridge and React monitoring dashboard.

## Before AI

Six years connecting enterprise systems:

- API integrations between enterprise systems, with payload mapping and data alignment between them.
- API gateways, proxies and reverse proxies in front of internal and partner services.
- IT service management platforms and the integrations around them.
- System design for how those systems fit together.

The AI work above grows out of it: MCP and A2A are integration contracts, and a model-serving control plane is a gateway with deployment state.

## Stack

Python · Go · Rust · Kafka · Postgres · ClickHouse · GCP · AWS · Kubernetes · Terraform

## Writing and contact

[Medium](https://medium.com/@mahmoudelaskare) · [LinkedIn](https://www.linkedin.com/in/mahmoud-alaskare-a81b0690)
