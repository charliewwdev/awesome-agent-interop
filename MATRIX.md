# Agent Interoperability Stack and Compatibility Matrix

This companion document provides architectural context for [README.md](README.md): the layered interoperability stack, acronym disambiguation, and a protocol support matrix across open-source gateways and agent frameworks.

## Architecture Stack

```mermaid
flowchart TD
    L6["Layer 6: Commerce, Payments & Edge Trust (AP2, ACP-Commerce, UCP, x402, MPP, TAP)"]
    L3["Layer 3: Agent-to-User & Editor Interfaces (AG-UI, A2UI, MCP Apps, ACP-Client, Open Responses)"]
    L1["Layer 1: Agent-to-Agent Communication (A2A, ANP, SLIM, Coral, LMOS, Agora, AITP, Poppy)"]
    L2["Layer 2: Agent-to-Tool, Data & Web (MCP, WebMCP, UTCP, NLWeb, llms.txt)"]
    L4["Layer 4: Packaging, Skills & Portable State (AGENTS.md, SKILL.md, MCPB, OASF, Agent Spec, .af, OMP)"]
    L5["Layer 5: Identity, Discovery & Registries (Agent Card, MCP Registry, AGNTCY Dir, ANS, NANDA, ERC-8004, SPIFFE)"]
    L7["Layer 7: Gateways, Control Planes & Sandboxes (agentgateway, ContextForge, Hybro, kagent, ToolHive, OpenSandbox)"]
    L8["Cross-Cutting: Observability, Conformance & Security (OTel GenAI, A2A TCK, MCP Inspector, OWASP Agentic)"]

    L6 --> L1
    L3 --> L1
    L1 --> L2
    L1 --> L4
    L2 --> L4
    L1 --> L5
    L2 --> L5
    L4 --> L7
    L5 --> L7
    L7 --> L8
```

## Acronym Disambiguation

Several active specifications share acronyms—most notably **ACP**. Use this table to distinguish them:

| Acronym | Full Name | Primary Steward | Scope | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ACP (Client)** | Agent Client Protocol | Zed Industries, JetBrains (`agentclientprotocol`) | Editor/IDE to coding agent (LSP-like) | Active |
| **ACP (Commerce)** | Agentic Commerce Protocol | OpenAI, Stripe (`agentic-commerce-protocol`) | Agent shopping carts, catalogs, and checkout | Active |
| **ACP (IBM)** | Agent Communication Protocol | IBM Research / BeeAI (`i-am-bee/acp`) | REST-based multi-agent messaging | Archived (merged into A2A in Aug 2025) |

## Core Protocol Layers Compared

| Protocol | Primary Layer | Transport / Wire Format | Discovery / Identity Mechanism | Steward |
| :--- | :--- | :--- | :--- | :--- |
| **MCP** | Agent-to-Tool / Context | JSON-RPC 2.0 (stdio, Streamable HTTP) | MCP Registry, OAuth 2.1 | Linux Foundation (AAIF) |
| **A2A** | Agent-to-Agent | JSON-RPC 2.0, HTTP+JSON, gRPC | Agent Card (`/.well-known/agent-card.json`) | Linux Foundation (AAIF) |
| **ANP** | Decentralized Agent Web | HTTPS, JSON-LD, E2E encrypted | W3C DID (`did:wba`) | Open community / W3C CG |
| **SLIM** | Agent Data Plane | Low-latency binary messaging | AGNTCY Identity (VCs) / SPIFFE | Linux Foundation (AGNTCY) |
| **AG-UI** | Agent-to-UI Transport | Event streams (SSE / WebSocket / HTTP) | Application-level auth | AG-UI Protocol |
| **A2UI** | Generative Native UI | Declarative JSON stream | Trusted client component catalog | A2UI Project |
| **ACP (Client)** | IDE-to-Coding-Agent | JSON-RPC (stdio, HTTP/WS) | ACP Registry | Agent Client Protocol |
| **UTCP** | Direct Tool Invocation | Native HTTP, gRPC, WS, CLI | UTCP manual / manifest | UTCP |
| **WebMCP** | Browser Page-to-Agent | Browser JS (`navigator.modelContext`) | Page origin / browser session | W3C WebML CG |
| **OMP** | Portable Agent Memory | Lightweight memory interchange format | Cross-harness memory transport | Open Memory Protocol (Mozilla, IBM et al.) |
| **Personal Agent Protocol (Poppy)** | Personal Agent-to-Company | HTTPS / APIs, web pages, company agents | Company discovery and scoped user sign-in | Personal Agent Protocol |
| **AP2** | Payment Authorization | Signed mandates (Checkout / Payment) | Cryptographic user consent proofs | FIDO Alliance |
| **x402 / MPP** | Machine Micropayments | HTTP `402 Payment Required` | Per-request settlement receipts | Coinbase / Stripe & Tempo |

## Gateways and Control Planes Matrix

Legend: **Native** = built-in first-class support; **Bridge/Plugin** = supported via adapter, extension, or companion project; **-** = not a primary target.

| Project | MCP | A2A | LLM Proxy | OASF / SLIM | OTel GenAI | License / Steward |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Agent Router](https://github.com/theagentrouter/agent-router) | Native | - | Native | - | Native | Apache-2.0 |
| [agentgateway](https://github.com/agentgateway/agentgateway) | Native | Native | Native | - | Native | Apache-2.0 (AAIF) |
| [AGNTCY App SDK](https://github.com/agntcy/app-sdk) | Native | Native | - | Native | Native | Apache-2.0 (LF AGNTCY) |
| [ContextForge](https://github.com/IBM/mcp-context-forge) | Native | Native | Bridge/Plugin | - | Native | Apache-2.0 (IBM) |
| [Docker MCP Gateway](https://github.com/docker/mcp-gateway) | Native | - | - | - | - | Apache-2.0 (Docker) |
| [Hybro](https://github.com/hybroai/hybro) | Native | Native | - | - | - | Apache-2.0 (Hybro AI) |
| [kagent](https://github.com/kagent-dev/kagent) | Native | Native | Native | - | Native | Apache-2.0 (CNCF) |
| [MCP Gateway and Registry](https://github.com/agentic-community/mcp-gateway-registry) | Native | Native | - | - | Native | Apache-2.0 |
| [ToolHive](https://github.com/stacklok/toolhive) | Native | - | - | - | Native | Apache-2.0 (Stacklok) |

## Agent Frameworks Interoperability Matrix

| Framework | Primary Languages | MCP | A2A | AG-UI | OTel GenAI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [BeeAI Framework](https://github.com/i-am-bee/beeai-framework) | Python, TypeScript | Native | Native | Bridge/Plugin | Native |
| [CrewAI](https://github.com/crewAIInc/crewAI) | Python | Native | Native | Native | Native |
| [Dapr Agents](https://github.com/dapr/dapr-agents) | Python | Native | Native | - | Native |
| [Google ADK](https://github.com/google/adk-python) | Python, TS, Go, Java | Native | Native | Bridge/Plugin | Native |
| [goose](https://github.com/aaif-goose/goose) | Rust (CLI/Desktop) | Native | - | - | Native |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Python, TypeScript | Native | Native | Native | Native |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Python, TypeScript | Native | Bridge/Plugin | Native | Native |
| [Mastra](https://github.com/mastra-ai/mastra) | TypeScript | Native | - | Native | Native |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Python, .NET, Go | Native | Native | Native | Native |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Python | Native | Bridge/Plugin | Bridge/Plugin | Native |
| [PydanticAI](https://github.com/pydantic/pydantic-ai) | Python | Native | Native | Native | Native |
| [Strands Agents](https://github.com/strands-agents/harness-sdk) | Python, TypeScript | Native | Native | Bridge/Plugin | Native |

---

Spotted an outdated cell or a new integration? Open a PR with a link to the official documentation or release notes verifying support.
