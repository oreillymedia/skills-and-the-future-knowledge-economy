# Skills and the Future Knowledge Economy

> A curated list of projects, research, and resources exploring the infrastructure for AI agents, Skills, and the emerging knowledge economy.

Inspired by [Tim O'Reilly's exploration](https://www.oreilly.com/radar/betting-against-the-bitter-lesson/) of how AI Skills, MCP servers, and agent tools are creating a new software ecosystem where programs are mixtures of natural language and code, and where the runtime is a large language model.

## Contents

- [Skill Marketplaces and Discovery](#skill-marketplaces-and-discovery)
- [Composability Patterns](#composability-patterns)
- [Protection Models](#protection-models)
- [Quality and Evaluation](#quality-and-evaluation)
- [Attribution and Compensation](#attribution-and-compensation)
- [Security Models](#security-models)
- [Contributing](#contributing)

## Skill Marketplaces and Discovery

Infrastructure for agents to find, evaluate, and pay for Skills.

- [Agent Skills](https://agentskills.io/) - Open format for packaging instructions, scripts, and resources that agents can discover and use. Originally developed by Anthropic, now an open standard adopted by Claude Code, Cursor, GitHub, VS Code, and many other agent products. Enables building capabilities once and deploying across multiple platforms.
- [MCP Server Cards](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127) - Metadata and discovery layer for Model Context Protocol servers
- [Google A2A (Agent-to-Agent) Protocol](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) - Protocol for how agents discover and negotiate with each other
- [Skills Over MCP Interest Group](https://github.com/modelcontextprotocol/experimental-ext-skills) - MCP community effort exploring how agent skills can be discovered and consumed through MCP primitives, including experimental findings and open standards proposals
- [Cloudflare Agent Skills Discovery RFC](https://github.com/cloudflare/agent-skills-discovery-rfc) - Domain-level skill discovery using `/.well-known/skills/` with integrity verification and progressive disclosure
- [NimbleBrain Registry](https://registry.nimbletools.ai/) - Skills registry with metadata support for discovery and distribution
- [Kiro Powers Directory](https://github.com/kirodotdev/powers/) - Plugin directory bundling skills with MCP servers

## Composability Patterns

Research and tools exploring how Skills, MCP servers, and agent tools chain together reliably.

- [McpGraph](https://github.com/TeamSparkAI/mcpGraph) - Complex skill for orchestrating directed graphs of MCP tool calls, demonstrating multi-server composition patterns
- [FastMCP 3.0 Skills](https://gofastmcp.com/servers/providers/skills) - Native skills provider for FastMCP with pull-based resource update model
- [NimbleBrain skill:// Resources](https://github.com/NimbleBrainInc) - Colocates skills as `skill://` resources on the server itself, enabling atomic versioning and installless availability
- [mcp-execution](https://github.com/bug-ops/mcp-execution) - Compiles MCP servers into skill packages for composable deployment

*Contributions wanted: Projects working on trust, payment, and quality propagation through chains of Skill invocations.*

## Protection Models

Solutions for sharing workflow intelligence and tacit knowledge without exposing proprietary competitive advantage.

- [Skilljack MCP](https://github.com/olaservo/skilljack-mcp) - Dynamic skill loading via MCP tools, resources, and prompts with runtime updates, enabling server-side skill management
- [skillsdotnet](https://github.com/PederHP/skillsdotnet) - Exploratory C# implementation compatible with FastMCP 3.0, includes interactive console chat client and sample server
- [AWS MCP Server](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) - Separates agent SOPs (skill-like guidance) from tool execution via `retrieve_agent_sop` + `call_aws` pattern

*Contributions wanted: Projects exploring server-side execution layers, public interfaces for Skills, or novel DRM-like solutions adapted for agent-readable context.*

## Quality and Evaluation

Testing frameworks and quality signals for Skills and agent tools.

- [Skilljack Evals](https://github.com/olaservo/skilljack-evals) - CLI for evaluating Agent Skills support across models and agent SDKs, measuring discoverability, instruction adherence, and output quality. Runs standalone or as a GitHub Action.
- [PydanticAI Skills](https://github.com/pydantic/pydantic-ai/pull/3780) - Agent skills with tools-based approach, contributing to testing patterns for skill reliability

*Contributions wanted: Projects building quality verification systems, CI/CD pipelines adapted for LLM-based software, or benchmarks for Skill adherence across models.*

## Attribution and Compensation

Economic infrastructure enabling knowledge creators to be compensated for the value their Skills generate.

*Contributions wanted: Projects working on the "circulatory system" of the AI economy, provenance tracking, micropayments for Skill usage, or mechanisms for value distribution to domain experts.*

## Security Models

Research and tools addressing prompt injection, tool poisoning, data exfiltration, and other security risks in agent systems.

- [Simon Willison on MCP Security Risks](https://simonw.substack.com/p/model-context-protocol-has-prompt) - Analysis of tool poisoning and prompt injection risks in Model Context Protocol

*Contributions wanted: Projects developing security models for composable, agent-discovered Skills; authentication and authorization frameworks; or sandboxing approaches for agent tool execution.*

## Contributing

This is a community-driven resource. Contributions are welcome and encouraged!

### How to Contribute

1. **Fork this repository**
2. **Add your project or resource** to the appropriate category
3. **Submit a pull request**

### Contribution Guidelines

- **Relevance**: Projects should relate to the infrastructure, economics, or governance of AI agents, Skills, MCP servers, or agent tools
- **Active**: Prefer projects that are actively maintained or research that is current
- **Description**: Include a brief, clear description of what the project does
- **Format**: Follow the existing format: `[Project Name](URL) - Brief description`
- **Quality**: Focus on projects that represent meaningful contributions to the ecosystem

### Suggesting New Categories

If you believe an important category is missing, open an issue to discuss it before submitting a PR.

### What to Contribute

We're particularly interested in:
- Tools and frameworks for building Skills or MCP servers
- Research papers on agent coordination, tool use, or AI economics
- Open standards or protocols for agent interoperability
- Case studies of Skills or agent systems in production
- Economic models for knowledge sharing in AI systems
- Security frameworks and threat models for agent systems

## Background

This list emerged from Tim O'Reilly's observation that we're in the early stages of a new software ecosystem where:
- Programs are mixtures of natural language context and deterministic code
- The runtime is a large language model
- Users are AI agents as much as humans
- Tacit knowledge becomes executable and tradeable

The infrastructure for this ecosystem—discovery mechanisms, protection models, security frameworks, and economic plumbing—is still being built. This list aims to track that work.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.

This project uses the [MIT License](LICENSE) for any original content.
