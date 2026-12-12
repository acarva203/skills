# Agent Skills Research Digest — 2026-12-12

A curated list of recent, notable resources on building agent skills. Sources were found by web search and have not been fully read. Adoption and usage figures come from vendors and are approximate.

## Standards & Skill Format
- **Donating Agent Skills to the Agentic AI Foundation**: Anthropic. https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation. On Oct 22, 2026, Anthropic moved governance of the SKILL.md spec (name, GitHub org, domain) to the Linux Foundation's AAIF; the format itself is unchanged.
- **AAIF announces Agent Skills, Open Responses, OpenEnv, OpenSandbox**: Linux Foundation. https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox. Covers the four projects the AAIF added on the same day, including OpenAI's Open Responses and Hugging Face's OpenEnv.
- **Agent Skills specification**: agentskills.io / GitHub. https://agentskills.io/home and https://github.com/agentskills/agentskills. The official spec: required `name` and `description`, plus optional `license`, `compatibility`, `metadata` and an experimental `allowed-tools`. The repo had no tagged releases as of early November.
- **Agent Skills open standard explained**: AgentsCamp. https://agentscamp.com/guides/skills/agent-skills-open-standard. A practical guide to portability: `.agents/skills/` works in Codex, Gemini CLI, Cursor, Copilot and OpenCode, while Claude Code reads `.claude/skills/`.

## Tool Integration (MCP)
- **The 2026-07-28 MCP Specification**: MCP Blog. https://blog.modelcontextprotocol.io/posts/2026-07-28/. The current spec makes the protocol stateless (removes `Mcp-Session-Id`), moves Tasks into an extension, and deprecates Roots, Sampling and Logging.
- **MCP 2026-07-28 changelog: every breaking change, with fixes**: Stacktree. https://stacktr.ee/blog/mcp-2026-spec-changes. A migration guide that also reports the Nov 11 move to a fixed six-month release schedule, with the next spec targeted for Mar 30, 2027.

## Prompting & Context Engineering
- **Prompting best practices**: Claude Platform Docs. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices. Official guidance for current Claude models, including conditional tool-use wording because newer models call tools more eagerly.
- **Effective context engineering for AI agents**: Anthropic Engineering. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents. The foundational post (Sept 2025) on curating the smallest set of high-signal tokens for each step.
- **A Practical Guide to Building AI Agents**: OpenAI. https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/. Advises getting the most out of one agent and its tool definitions before splitting work across several agents.
- **Context engineering techniques for AI agents (2026)**: Atlan. https://atlan.com/know/ai-agent/context-engineering/context-engineering-techniques-ai-agents/. Groups techniques as Write, Select, Compress and Isolate, and explains why their order matters. Vendor content.

## Frameworks
- **Introducing eve 1.0**: Vercel. https://vercel.com/blog/eve-is-now-generally-available (repo: https://github.com/vercel/eve). An Apache-2.0 TypeScript framework for agents defined as a directory of files, now GA, with durable sessions, sandboxes, subagents, skills and evals.
- **Microsoft Agent Framework releases**: GitHub. https://github.com/microsoft/agent-framework/releases. The successor to AutoGen, which was archived in Oct 2026. Pin versions: an incident was reported for unpinned installs on Nov 17.
- **Agent S v0.3.5**: Simular. https://github.com/simular-ai/agent-s. An open-source computer-use agent; the Nov 26 release adds macOS sandbox VPN support.

## Reasoning & Self-Improving Skills (Research)
- **Skill-V: Verifiable Self-Evolving Skill Library for Interactive Agents**: arXiv 2610.11781 (Oct 2026). https://arxiv.org/abs/2610.11781v1. Treats skills as versioned, falsifiable contracts that environment outcomes revise over time.
- **MetaSkill-Evolve**: arXiv 2607.05297 (Jul 2026). https://arxiv.org/html/2607.05297v1. Treats editable Markdown procedures as skills and improves them through meta-skill evolution on two timescales. Closely tied to the SKILL.md format.
- **SkillSmith: Co-Evolving Skills and Tools**: arXiv 2606.01314. https://arxiv.org/html/2606.01314v1. Evolves an agent's skills and its tools together.
- **Self-Improvements in Modern Agentic Systems: A Survey**: arXiv 2607.13104. https://arxiv.org/html/2607.13104v1. An overview of self-improvement methods for agents.
- **Awesome-Agentic-Reasoning**: GitHub. https://github.com/weitianxin/Awesome-Agentic-Reasoning. The paper list that accompanies the TMLR survey on agentic reasoning (planning, tool use, memory).

## Evaluation
- **AgentEscapeBench**: arXiv 2605.07926. https://arxiv.org/abs/2605.07926. Escape-room tasks that test tool-grounded reasoning over long dependency chains; the best model falls from 90% to 60% as chains get deeper.
- **ASTRA-bench**: arXiv 2603.01357. https://arxiv.org/abs/2603.01357. 2,413 tool-use scenarios that use personal user context; generating correct arguments is the main bottleneck.
- **General AgentBench / test-time scaling**: arXiv 2602.18998. https://arxiv.org/html/2602.18998v1. Tests general agents across search, coding and tool use together; they score lower than on domain-specific benchmarks.
- **MCPAgentBench**: arXiv 2512.24565. https://arxiv.org/html/2512.24565v5. Real-world MCP tool-use tasks, from single calls to parallel multi-step calls.

## Skill Security
- **Malicious Agent Skills in the Wild**: arXiv 2602.06547. https://arxiv.org/html/2602.06547v1. A large-scale empirical study of malicious skills in marketplaces.
- **MalSkills: neuro-symbolic detection of malicious skills**: arXiv 2603.27204. https://arxiv.org/html/2603.27204. A detection approach that analyzes all of a skill's artifacts together.
- **ToxicSkills study**: Snyk. https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/. Found at least one security flaw in 36.8% of about 4,000 ClawHub and skills.sh skills, and 1,467 malicious payloads.
- **SKILL.md and agent context poisoning**: Cloud Security Alliance. https://labs.cloudsecurityalliance.org/research/csa-research-note-skill-md-agent-context-poisoning-20260506/. A research note on SKILL.md as a new supply-chain attack surface.

## Most relevant to this repo
1. The AAIF move does not change the skill format, but it is worth watching agentskills.io for versioned spec releases and for its planned security guidance.
2. For cross-tool portability, consider shipping skills under both `.agents/skills/` and `.claude/skills/`.
3. Skill-V and MetaSkill-Evolve suggest adding behavioral acceptance criteria to skills so they can be evaluated and revised.
