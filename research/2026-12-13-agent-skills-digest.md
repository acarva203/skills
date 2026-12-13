# Agent Skills & Frameworks Digest — 2026-12-13

Curated by a scheduled research run. "New" = surfaced Oct–Dec 2026. Items marked *(secondary)* come from blogs/roundups, not primary sources.

## Skills standard (SKILL.md)
- **Agent Skills open standard** — agentskills.io — https://agentskills.io — The SKILL.md spec (name + description frontmatter, body ≤ ~500 lines / 5k tokens, progressive loading).
- **Governance move to AAIF / Linux Foundation (Oct 2026)** *(secondary)* — AgentsCamp — https://agentscamp.com/guides/skills/agent-skills-open-standard — Reports that Anthropic donated the Agent Skills name, GitHub org and agentskills.io domain to the Linux Foundation's AAIF, with 70+ adopting platforms.
- **SKILL.md in 2026: Authoring, Portability, Security** *(secondary)* — niteagent — https://niteagent.com/blog/agent-skills-skillmd-authoring-portability-security/ — Practical notes on portable skill authoring and supply-chain/security concerns. Note: skill folder paths differ by tool (`.claude/skills/` vs `.agents/skills/`), so check each tool's docs.
- **Best new agent skills, Dec 2026** *(secondary)* — StackPicks — https://stackpicks.dev/blog/best-new-agent-skills-december-2026 — Roundup of community skills for Claude Code and Codex. Useful for ideas; quality varies.

## Prompting & context engineering
- **The components of agent memory (Nov 6, 2026)** — Anthropic Engineering — https://www.anthropic.com/research/components-of-agent-memory — Anthropic's new breakdown of the building blocks of agent memory. **NEW**
- **Building strong safety evaluations (Nov 13, 2026)** — Anthropic Engineering — https://www.anthropic.com/research/building-strong-safety-evaluations — How Anthropic designs evals for safety-relevant agent behavior. **NEW**
- **Effective context engineering for AI agents** — Anthropic — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents — Foundational guide: find the smallest high-signal token set; covers compaction, note-taking and sub-agents.
- **Effective harnesses for long-running agents** — Anthropic — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents — Initializer agent + progress file + git history pattern for multi-session work.
- **Context engineering: memory, compaction, tool clearing** — Claude Cookbook — https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools — Runnable examples of context-management primitives.
- **OpenAI Agents guide (updated Oct 2026)** — OpenAI — https://developers.openai.com/api/docs/guides/agents — Entry point for function calling, MCP and hosted tools in OpenAI's stack.

## Tool integration (MCP)
- **MCP 2026-07-28 specification** — modelcontextprotocol.io — https://modelcontextprotocol.io/specification/2026-07-28/changelog — Stateless core (no protocol sessions), Multi Round-Trip Requests, Tasks moved to an extension, Roots/Sampling/Logging deprecated, Client ID Metadata Documents replace DCR.
- **The New MCP Roadmap (Aug 2026)** — MCP Blog — https://blog.modelcontextprotocol.io/posts/mcp-roadmap/ — Five priority areas, including server-initiated events and promoting Tasks into the spec. The next revision is rumored for ~Mar 2027 (unverified).
- **Scaling agent infra with MCP stateless updates** — Google Developers Blog — https://developers.googleblog.com/scaling-ai-agent-infrastructure-with-the-mcp-stateless-updates/ — What the stateless transport means for horizontally scaled servers.

## Frameworks
- **Microsoft Agent Framework** — GitHub — https://github.com/microsoft/agent-framework/releases — The AutoGen + Semantic Kernel successor. The latest releases are python-1.27.0 and dotnet-1.29.0 (Dec 8, 2026). **AutoGen was archived in Oct 2026** *(secondary)*, so migrate from it.
- **Vercel eve 1.0 (GA Nov 15, 2026)** *(secondary)* — via Firecrawl roundup — https://www.firecrawl.dev/blog/best-open-source-agent-frameworks — Apache-2.0 TypeScript framework for durable agents.
- **Top agent frameworks, Nov 2026** *(secondary)* — Shakudo — https://www.shakudo.io/blog/top-9-ai-agent-frameworks — Comparison of LangGraph, CrewAI, OpenAI Agents SDK, Pydantic AI, Mastra, smolagents and others.

## Reasoning, planning & memory (research)
- **Survey of Agentic Reasoning for LLMs** — arXiv 2601.12538 (TMLR) — https://arxiv.org/abs/2601.12538 — Planning, tool use, search, self-evolving and multi-agent reasoning. Companion list: https://github.com/weitianxin/Awesome-Agentic-Reasoning
- **Memory for Autonomous LLM Agents** — arXiv 2603.07670 — https://arxiv.org/abs/2603.07670 — Write-manage-read framework. Models near-perfect on LoCoMo drop to 40–60% on MemoryArena.
- **Toward Efficient Agents: Memory, Tool Use, Planning** — arXiv 2601.14192 — https://arxiv.org/abs/2601.14192 — Efficiency-centric survey. Paper list: https://github.com/yxf203/Awesome-Efficient-Agents

## Evaluation
- **Do More Agents Help? (BenchAgent)** — arXiv 2606.05670 — https://arxiv.org/abs/2606.05670v1 — Under a matched protocol, at most 1 of 6 multi-agent systems beat a single-agent baseline.
- **General AgentBench** — arXiv 2602.18998 — https://arxiv.org/html/2602.18998v1 — Unified search/coding/reasoning/tool environment. Shows big drops versus domain-specific benchmarks.
- **AgentLAB** — arXiv 2602.16901 — https://arxiv.org/abs/2602.16901 — 644 long-horizon attack cases across 28 environments. Agents are highly susceptible.
- **AgentProp-Bench** — arXiv 2604.16706 — https://arxiv.org/html/2604.16706v1 — Tool-agent tasks plus a study of LLM-judge reliability.
- **Pilot audit of 12 agent benchmark papers** — arXiv 2605.21404 — https://arxiv.org/abs/2605.21404 — Cost and harness details are often unreported. Proposes an open scoring schema.

## Relevance to this repo
- The skills standard moving under neutral governance argues for keeping `skills/*/SKILL.md` strictly spec-compliant (only name and description required, bodies under 500 lines), which `scripts/validate_skills.sh` could enforce.
- BenchAgent's single- vs multi-agent result is a useful prior before splitting Jira skills into sub-agents.
