# Contributing to Awesome Agent Interoperability

Thanks for helping keep this directory accurate, neutral, and useful. Please review these guidelines before opening a pull request or issue.

## Scope and Inclusion Criteria

This list focuses on **agent interoperability across frameworks, tools, user interfaces, identity boundaries, and organizations**.

### What Belongs Here

- Open specifications, RFCs, Internet-Drafts, and W3C/LF/CNCF/FIDO/OWASP standards for agent interoperability.
- Open-source gateways, control planes, registries, directories, sandboxes, and protocol bridges (for example A2A-to-MCP).
- Open-source conformance test kits, inspectors, observability schemas, and security auditing tools.
- Interoperable agent frameworks with documented support for open interop protocols (MCP, A2A, AG-UI, ACP, OASF, OTel GenAI).
- Peer-reviewed papers, widely cited arXiv surveys, and related curated lists.

### What Does Not Belong Here

- Individual MCP servers or single-service tool wrappers (submit those to [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) or the official [MCP Registry](https://github.com/modelcontextprotocol/registry)).
- Closed-source commercial products without an open specification, open-source gateway/adapter, or public conformance SDK.
- General-purpose LLM wrappers or single-framework demos that do not advance cross-boundary interoperability.
- Unmaintained or archived repositories, unless listed under **Historical and Merged Protocols** to document protocol lineage.

## Formatting Rules

`README.md` is linted with [`awesome-lint`](https://github.com/sindresorhus/awesome-lint) and checked for broken links in CI.

1. Add one item per pull request (unless adding closely paired official spec and SDK links on the same line).
2. Follow the exact entry syntax:
   ```markdown
   - [Project Name](https://canonical-url) - Concise, neutral one-sentence description ending with a period.
   ```
3. Keep entries sorted **alphabetically** within each section.
4. Use canonical URLs with **no trailing slashes** and **no tracking parameters**.
5. Avoid marketing superlatives ("revolutionary", "best-in-class", "world's first") and avoid emojis.
6. If updating [MATRIX.md](MATRIX.md), include a link in your PR description to the documentation or release proving protocol support.
7. Run `npx awesome-lint` locally before pushing:
   ```bash
   npx awesome-lint
   ```

## Updating Merged or Archived Protocols

Agent standards consolidate rapidly. If a listed protocol merges into another standard or archives its repository, open a PR moving it to **Historical and Merged Protocols** with a short note citing the announcement and successor.
