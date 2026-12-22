# Awesome Agent Interoperability [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open protocols, standards, registries, gateways, bridges, conformance suites, and interoperable runtimes for AI agents working across framework and organizational boundaries.

For an architectural layer diagram, acronym disambiguation (including the three distinct ACP standards), and a protocol compatibility matrix across frameworks and gateways, see [MATRIX.md](MATRIX.md).

## Contents

- [Standards Bodies and Foundations](#standards-bodies-and-foundations)
- [Agent-to-Agent Communication Protocols](#agent-to-agent-communication-protocols)
- [Tool, Data, and Web Context Protocols](#tool-data-and-web-context-protocols)
- [User Interface and Editor Protocols](#user-interface-and-editor-protocols)
- [Packaging, Skills, and Portable State](#packaging-skills-and-portable-state)
- [Identity, Discovery, and Registries](#identity-discovery-and-registries)
- [Commerce, Payments, and Edge Trust](#commerce-payments-and-edge-trust)
- [Gateways, Control Planes, and Sandboxes](#gateways-control-planes-and-sandboxes)
- [Protocol Bridges and Adapters](#protocol-bridges-and-adapters)
- [Interoperable Agent Frameworks](#interoperable-agent-frameworks)
- [Conformance, Testing, and Observability](#conformance-testing-and-observability)
- [Security Standards and Auditing](#security-standards-and-auditing)
- [Papers and Surveys](#papers-and-surveys)
- [Related Awesome Lists](#related-awesome-lists)
- [Historical and Merged Protocols](#historical-and-merged-protocols)

## Standards Bodies and Foundations

- [Agentic AI Foundation (AAIF)](https://aaif.io) - Linux Foundation neutral home for open agentic standards including MCP, A2A, goose, AGENTS.md, Agent Skills, agentgateway, OpenSandbox, and Open Responses.
- [AGNTCY](https://github.com/agntcy) - Linux Foundation open-source collective building Internet of Agents infrastructure across schemas, messaging, directories, and decentralized identity.
- [Eclipse LMOS](https://github.com/eclipse-lmos) - Eclipse Foundation project developing open multi-agent platform standards and enterprise runtime specifications.
- [IETF WIMSE Working Group](https://datatracker.ietf.org/wg/wimse/about) - Internet Engineering Task Force working group standardizing workload identity and token propagation across multi-system environments.
- [Interoperable Context](https://interoperable-context.org/letter) - Cross-industry working group and open letter committing to portable, interoperable agent context standards building on MCP, AGENTS.md, Agent Skills, and Agent Plugins.
- [NIST CAISI](https://www.nist.gov/caissi) - National Institute of Standards and Technology initiative advancing AI agent standards, identity alignment, and security evaluations.
- [W3C AI Agent Protocol Community Group](https://www.w3.org/community/agentprotocol) - World Wide Web Consortium community group incubating web-native agent discovery, identity, and communication specifications.

## Agent-to-Agent Communication Protocols

- [A2A (Agent2Agent Protocol)](https://github.com/a2aproject/A2A) - Open protocol under AAIF for peer-to-peer agent discovery via Agent Cards, task lifecycles, streaming, and delegation over JSON-RPC, HTTP+JSON, and gRPC.
- [A2A Official SDKs and Samples](https://github.com/a2aproject/a2a-samples) - Multi-language reference samples complementing the official [Python](https://github.com/a2aproject/a2a-python), [JavaScript/TypeScript](https://github.com/a2aproject/a2a-js), [Go](https://github.com/a2aproject/a2a-go), [Java](https://github.com/a2aproject/a2a-java), and [.NET](https://github.com/a2aproject/a2a-dotnet) SDKs.
- [Agent Protocol](https://github.com/agi-inc/agent-protocol) - Framework-agnostic REST API specification for interacting with, controlling, and evaluating autonomous agents.
- [Agora Protocol](https://github.com/agora-protocol/python) - Meta-protocol enabling LLM agents to dynamically negotiate structured communication routines, paired with the [OpenZiti zero-trust overlay](https://github.com/openziti/agora).
- [AITP (Agent Interaction and Transaction Protocol)](https://github.com/nearai/aitp) - Specification from NEAR AI for cross-trust-boundary agent messaging, capability handshakes, and native payment extensions.
- [ANP (Agent Network Protocol)](https://github.com/agent-network-protocol/AgentNetworkProtocol) - Decentralized open-web agent communication standard built on W3C DIDs (`did:wba`) and JSON-LD, with multi-language [SDKs](https://github.com/agent-network-protocol/anp) and [W3C CG specs](https://github.com/w3c-cg/ai-agent-protocol).
- [Coral Protocol](https://github.com/Coral-Protocol/coral-server) - Open multi-agent coordination server and policy execution rails, alongside the [Coral execution gateway](https://github.com/withcoral/coral).
- [Eclipse LMOS ARC](https://github.com/eclipse-lmos/arc) - Agent runtime and protocol framework under Eclipse LMOS with a Kubernetes [multi-agent reference setup](https://github.com/eclipse-lmos/lmos-demo).
- [Personal Agent Protocol (Poppy)](https://personalagentprotocol.org) - Open protocol enabling personal agents to discover participating companies, sign users in with scoped permissions, and act across APIs, web pages, and company agents, backed by its [GitHub specification](https://github.com/personal-agent-protocol/personal-agent-protocol).
- [SLIM (Secure Low-Latency Interactive Messaging)](https://github.com/agntcy/slim) - High-performance AGNTCY data plane carrying A2A, MCP, and group agent messages, backed by the [SLIM specification](https://github.com/agntcy/slim-spec), [language bindings](https://github.com/agntcy/slim-bindings), and [OpenTelemetry integration](https://github.com/agntcy/slim-otel).
- [uAgents](https://github.com/fetchai/uAgents) - Lightweight Python framework by Fetch.ai for building decentralized, interoperable agent microservices.

## Tool, Data, and Web Context Protocols

- [FastMCP](https://github.com/PrefectHQ/fastmcp) - Python framework for building, proxying, and composing Model Context Protocol servers and clients.
- [llms.txt](https://github.com/AnswerDotAI/llms-txt) - Markdown root-manifest convention (`/llms.txt`) allowing websites and repositories to expose structured documentation to language models and agents.
- [MCP (Model Context Protocol)](https://github.com/modelcontextprotocol/modelcontextprotocol) - Open JSON-RPC 2.0 standard under AAIF connecting agents to tools, data resources, and prompts via stdio and Streamable HTTP, with official [Python](https://github.com/modelcontextprotocol/python-sdk), [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk), [Go](https://github.com/modelcontextprotocol/go-sdk), [Rust](https://github.com/modelcontextprotocol/rust-sdk), [Java](https://github.com/modelcontextprotocol/java-sdk), and [C#](https://github.com/modelcontextprotocol/csharp-sdk) SDKs plus [reference servers](https://github.com/modelcontextprotocol/servers).
- [NLWeb](https://github.com/nlweb-ai/NLWeb) - Open protocol turning websites into natural-language and MCP-compatible endpoints using Schema.org metadata and vector retrieval.
- [UTCP (Universal Tool Calling Protocol)](https://github.com/universal-tool-calling-protocol/utcp-specification) - Proxy-free specification allowing agents to discover and invoke native HTTP, gRPC, WebSocket, and CLI endpoints directly without wrapper servers.
- [WebMCP](https://github.com/webmachinelearning/webmcp) - W3C Web Machine Learning Community Group specification exposing web page JavaScript tools to browser agents via `navigator.modelContext`, with [Chrome Labs developer tools](https://github.com/GoogleChromeLabs/webmcp-tools).

## User Interface and Editor Protocols

- [A2UI (Agent-to-User Interface)](https://github.com/a2ui-project/a2ui) - Declarative JSON streaming protocol enabling agents to compose native client UIs from a trusted component catalog without sending executable code.
- [ACP (Agent Client Protocol)](https://github.com/agentclientprotocol/agent-client-protocol) - LSP-style JSON-RPC protocol connecting code editors and IDEs to local or remote AI coding agents, paired with the [ACP Registry](https://github.com/agentclientprotocol/registry).
- [AG-UI (Agent-User Interaction Protocol)](https://github.com/ag-ui-protocol/ag-ui) - Lightweight, bidirectional, event-based runtime protocol connecting agent backends to interactive user-facing applications.
- [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) - Official MCP extension enabling tools to render interactive, sandboxed HTML5 web views directly inside host applications.
- [MCP-UI](https://github.com/MCP-UI-Org/mcp-ui) - Open UI resource toolkit and SDK for delivering rich interactive interfaces over the Model Context Protocol.
- [Open Responses](https://github.com/openresponses/openresponses) - Open multi-provider specification under AAIF for structured model and agent response streams, tool calls, and multimodal outputs.

## Packaging, Skills, and Portable State

- [Agent File (.af)](https://github.com/letta-ai/agent-file) - Open serialization format by Letta for packaging stateful agents, memory blocks, configurations, and attachments into portable files.
- [Agent Skills](https://github.com/agentskills/agentskills) - Open `SKILL.md` folder standard under AAIF for packaging portable agent instructions, scripts, and references with progressive disclosure.
- [AGENTS.md](https://github.com/agentsmd/agents.md) - Open repository-level instruction convention under AAIF giving coding agents consistent project context, commands, and rules.
- [MCPB (MCP Bundles)](https://github.com/modelcontextprotocol/mcpb) - Single-click `.mcpb` archive specification (formerly Desktop Extensions / DXT) for distributing local MCP servers with a `manifest.json`.
- [OASF (Open Agentic Schema Framework)](https://github.com/agntcy/oasf) - AGNTCY attribute-based taxonomy and schema standard describing agent skills, domains, and metadata, with [OASF Server](https://github.com/agntcy/oasf-server) and [OASF SDK](https://github.com/agntcy/oasf-sdk).
- [Open Agent Spec](https://github.com/oracle/agent-spec) - Declarative JSON/YAML specification by Oracle for defining portable agents and workflows decoupled from runtime frameworks.
- [Open Memory Protocol (OMP)](https://openmemoryprotocol.org) - Lightweight open protocol co-convened with Mozilla and IBM for moving and sharing AI-agent memory across harnesses and memory stores, maintained in its [GitHub repository](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol).

## Identity, Discovery, and Registries

- [Agent Name Service (ANS)](https://github.com/agentnameservice/ans) - DNS-inspired naming, PKI certificate verification, and transparency-log registry for AI agents, defined in the [ANS specification](https://github.com/agentnameservice/ans-spec) with an [OWASP-aligned implementation](https://github.com/ruvnet/Agent-Name-Service).
- [AGNTCY Directory](https://github.com/agntcy/dir) - Distributed peer-to-peer directory service for publishing and discovering multi-agent systems, OASF records, and MCP servers.
- [AGNTCY Identity](https://github.com/agntcy/identity) - Verifiable-credential identity framework for onboarding and verifying AI agents and MCP servers, with [identity specifications](https://github.com/agntcy/identity-spec) and [identity service](https://github.com/agntcy/identity-service).
- [ERC-8004 (Trustless Agents)](https://eips.ethereum.org/EIPS/eip-8004) - Ethereum standard defining on-chain Identity, Reputation, and Validation registries, supported by [reference contracts](https://github.com/erc-8004/erc-8004-contracts), [documentation](https://github.com/ERC8004/ERC8004-Docs), [deployment tooling](https://github.com/Sperax/erc8004-agents), and [commerce SDKs](https://github.com/daydreamsai/lucid-agents).
- [MCP Registry](https://github.com/modelcontextprotocol/registry) - Official community-driven registry service for discovering and verifying Model Context Protocol servers.
- [Project NANDA](https://github.com/projnanda/projnanda) - MIT Media Lab initiative building decentralized Agentic Web indexes and a [cross-protocol adapter](https://github.com/projnanda/adapter) spanning MCP, A2A, and HTTPS.
- [SPIRE (SPIFFE Runtime Environment)](https://github.com/spiffe/spire) - CNCF workload attestation toolchain issuing short-lived cryptographic SVIDs used to anchor AI agent runtime identity.

## Commerce, Payments, and Edge Trust

- [Agentic Commerce Protocol (ACP)](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) - Open checkout, cart, product feed, and delegated payment token specification co-developed by OpenAI and Stripe.
- [AP2 (Agent Payments Protocol)](https://github.com/google-agentic-commerce/AP2) - Open authorization protocol (contributed to the FIDO Alliance) using cryptographically signed checkout and payment mandates to bound user-delegated agent spending.
- [MPP (Machine Payments Protocol)](https://github.com/tempoxyz/mpp) - Per-request HTTP 402 payment standard co-authored by Stripe and Tempo, with [protocol specifications](https://github.com/tempoxyz/mpp-specs) and [Stripe reference samples](https://github.com/stripe-samples/machine-payments).
- [TAP (Trusted Agent Protocol)](https://github.com/visa/trusted-agent-protocol) - Cryptographic Know-Your-Agent edge verification framework by Visa using RFC 9421 HTTP Message Signatures and Web Bot Auth.
- [UCP (Universal Commerce Protocol)](https://github.com/Universal-Commerce-Protocol/ucp) - Composable retail commerce standard spanning product discovery, identity linking, carts, checkout, and order management.
- [x402](https://github.com/coinbase/x402) - Open HTTP `402 Payment Required` settlement protocol by Coinbase enabling instant programmatic machine-to-machine micropayments.

## Gateways, Control Planes, and Sandboxes

- [Agent Router (formerly Envoy AI Gateway)](https://github.com/theagentrouter/agent-router) - Envoy-based gateway managing routing, authentication, quotas, and telemetry across inference backends and MCP servers.
- [agentgateway](https://github.com/agentgateway/agentgateway) - Rust-native agentic data plane under AAIF routing LLM, MCP, and A2A traffic with Kubernetes Gateway API integration and OAuth enforcement.
- [AGNTCY App SDK](https://github.com/agntcy/app-sdk) - Unified factory SDK wiring SLIM/NATS transports, OASF schemas, directory lookups, and identity across multi-agent applications.
- [ai-panel](https://github.com/ai-dashboad/ai-panel) - MIT-licensed self-hosted AI API gateway in Go (Kratos) and React that exposes OpenAI- and Anthropic-compatible endpoints, translates between the two protocols, and manages upstream key pools with automatic failover, rate limits, and prepaid usage billing.
- [ContextForge](https://github.com/IBM/mcp-context-forge) - IBM-sponsored multi-protocol AI gateway, registry, and translator federating MCP, A2A, REST, and gRPC endpoints with RBAC and OpenTelemetry.
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) - Container-isolated MCP gateway and CLI plugin providing centralized secrets and OAuth management.
- [Hybro](https://github.com/hybroai/hybro) - Self-hosted A2A control plane for running, gating, and recording agent workflows, paired with [hybro-hub](https://github.com/hybroai/hybro-hub) for local-to-cloud relaying.
- [kagent](https://github.com/kagent-dev/kagent) - CNCF Sandbox Kubernetes-native framework and control plane for deploying and governing autonomous AI agents.
- [LiteLLM](https://github.com/BerriAI/litellm) - OpenAI-compatible multi-provider model proxy and virtual-key gateway widely paired with MCP and agent routers.
- [MCP Gateway and Registry](https://github.com/agentic-community/mcp-gateway-registry) - Apache 2.0 control plane supporting MCP federation alongside A2A discovery and reverse-proxy routing.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Container-backed multi-language sandbox platform isolating coding agents, browsers, and untrusted tool execution.
- [ToolHive](https://github.com/stacklok/toolhive) - Containerized runtime and registry by Stacklok for running, isolating, and configuring MCP servers safely.

## Protocol Bridges and Adapters

- [a2a-adapter](https://github.com/hybroai/a2a-adapter) - Adapter SDK wrapping agent frameworks, workflow engines, and CLIs into A2A-compatible servers with generated Agent Cards.
- [a2a-registry-bridge-mcp](https://github.com/khoap1220-hue/a2a-registry-bridge-mcp) - Zero-dependency Python bidirectional A2A-to-MCP bridge with multi-registry discovery and Ed25519 Agent Card verification.
- [a2a-robots](https://github.com/hybroai/a2a-robots) - SDK exposing physical robots as A2A agents with built-in safety boundaries.
- [a2a-to-mcp](https://github.com/AmirK-S/a2a-to-mcp) - TypeScript stateless protocol translator exposing A2A agents as callable tools on an MCP server.

## Interoperable Agent Frameworks

- [BeeAI Framework](https://github.com/i-am-bee/beeai-framework) - Python and TypeScript agent framework supporting native A2A and MCP interoperability.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent orchestration framework with MCP, A2A, and AG-UI integrations.
- [Dapr Agents](https://github.com/dapr/dapr-agents) - Durable, actor-based multi-agent runtime built on Dapr with MCP and A2A support.
- [Google ADK](https://github.com/google/adk-python) - Code-first multi-language Agent Development Kit with first-class A2A and MCP support.
- [goose](https://github.com/aaif-goose/goose) - Extensible open-source local AI agent under AAIF natively integrating MCP servers and Agent Skills.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful graph orchestration framework supporting MCP, A2A, and AG-UI protocols.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data and agent workflow platform integrating MCP, AG-UI, and AGNTCY tooling.
- [Mastra](https://github.com/mastra-ai/mastra) - TypeScript framework for AI agents and workflows with native MCP and AG-UI support.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Multi-language agent framework succeeding AutoGen and Semantic Kernel with MCP, A2A, and AG-UI interoperability.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight Python multi-agent SDK supporting MCP tool servers and Open Responses.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework with built-in MCP, A2A, and AG-UI support.
- [Strands Agents](https://github.com/strands-agents/harness-sdk) - Lightweight model-driven Python and TypeScript agent harness SDK with native MCP and A2A support.

## Conformance, Testing, and Observability

- [A2A Agent Inspector](https://github.com/hybroai/a2a-agent-inspector) - FastAPI and Next.js inspection tool for testing and validating A2A protocol compliance.
- [A2A Inspector](https://github.com/a2aproject/a2a-inspector) - Official web-based debugger and validator for A2A Agent Cards and multi-transport traffic.
- [A2A TCK](https://github.com/a2aproject/a2a-tck) - Official Technology Compatibility Kit verifying A2A server compliance across JSON-RPC, HTTP+JSON, and gRPC.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Official interactive web, CLI, and TUI debugger for inspecting MCP server capabilities and protocol frames.
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions) - Standard cross-framework spans, metrics, and events (`gen_ai.agent.*`) for tracing multi-agent workflows, alongside the [GenAI conventions workspace](https://github.com/open-telemetry/semantic-conventions-genai).

## Security Standards and Auditing

- [OWASP Agentic AI Goat](https://github.com/OWASP/OWASP-Agentic-AI-Goat) - Deliberately vulnerable agentic application for learning and testing agent attack and defense techniques.
- [OWASP Agentic Skills Top 10](https://github.com/OWASP/www-project-agentic-skills-top-10) - Risk taxonomy cataloging top security vulnerabilities in portable agentic skills and multi-step execution.
- [OWASP Agentic Threat Auditor](https://github.com/OWASP/Agentic-Threat-Auditor) - Dynamic red-teaming toolkit for auditing autonomous agents against excessive agency and control bypasses.
- [OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook) - Structured engineering playbook for hardening multi-agent architectures and protocol boundaries.

## Papers and Surveys

- [A Survey of Agent Interoperability Protocols: MCP, ACP, A2A, and ANP](https://arxiv.org/abs/2505.02279) - Comparative architectural survey and phased adoption roadmap across core agent protocols (Ehtesham et al., 2025).
- [A Survey of AI Agent Protocols](https://arxiv.org/abs/2504.16736) - Two-dimensional taxonomy classifying context-oriented and inter-agent protocols with performance and security analysis (2025).
- [Building a Secure Agentic AI Application Leveraging A2A Protocol](https://arxiv.org/abs/2504.16902) - Practical architectural and security analysis of deploying A2A across multi-agent boundaries (2025).

## Related Awesome Lists

- [awesome-a2a](https://github.com/ai-boost/awesome-a2a) - Curated list dedicated specifically to the Agent2Agent (A2A) protocol ecosystem.
- [awesome-agent-protocols (commune-dev)](https://github.com/commune-dev/awesome-agent-protocols) - Curated list focused on agent communication channels such as email, SMS, webhooks, and queues.
- [awesome-agent-protocols (insodimension)](https://github.com/insodimension/awesome-agent-protocols) - Layer-by-layer directory of AI agent communication protocols.
- [Awesome-AIAgent-Protocol](https://github.com/zoe-yyx/Awesome-AIAgent-Protocol) - Academic and protocol taxonomy directory dividing context-oriented and inter-agent protocols.
- [awesome-erc8004](https://github.com/sudeepb02/awesome-erc8004) - Community directory of ERC-8004 Trustless Agents implementations and tools.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Comprehensive directory of individual Model Context Protocol servers.

## Historical and Merged Protocols

- [ACP (IBM BeeAI Agent Communication Protocol)](https://github.com/i-am-bee/acp) - REST-native multimodal agent protocol archived after merging into A2A under the Linux Foundation in August 2025.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
