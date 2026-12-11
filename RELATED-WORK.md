# Related work and originality

The idea is not a claim to have invented shorthand, DSLs, or command routing. The proposed differentiation is a shared, composable, human-readable intent vocabulary across different agents, tools and domains, with safe deterministic execution when possible.

## Reuse candidates
| Project | Relevance / investigation |
|---|---|
| [Microsoft TypeAgent](https://github.com/microsoft/TypeAgent) | Typed actions, grammar and routing; inspect before implementing a parser |
| [AGENTS.md](https://agents.md/) | Portable repository instructions |
| [Agent Skills](https://agentskills.io/) | Reusable procedures and skills |
| [OpenCode](https://opencode.ai/) | Custom commands and templates |
| [Charlie](https://github.com/henriquemoody/charlie) | Shared agent configuration; verify suitability |
| [Open Agent Hub](https://github.com/guanyang/open-agent-hub) | Sharing commands and configuration; verify suitability |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre) | Deterministic explicit operational commands; verify implementation |
| [SLANG](https://github.com/riktar/slang) | Multi-agent orchestration language; compare scope |
| [AIChat](https://github.com/sigoden/aichat) | CLI workflows, macros and agent configuration |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Concise agent outputs; complementary rather than replacement |

Also compare slash commands, prompt shortcuts, shell aliases, DSLs, MCP and A2A. Internal neural representations (sometimes called neuralese) are distinct from a human-readable language.

## Competitive landscape — 2026-12-11 (oss alt?)

Additional candidates from the follow-up discussion:

| Project | Potential overlap |
|---|---|
| [Agent Toolkit](https://github.com/donmik/agent-toolkit) | Shared commands and workflows across agents |
| [AIWG](https://docs.aiwg.io/) | Portable commands, skills and workflows |
| [Agent SH](https://github.com/dundeezhang/agent-sh) | Combining shell commands with AI interaction |

### Preliminary feature comparison

The following is a qualitative working hypothesis from discussion, not a verified feature audit. A dash means not identified in this review, not proven absent. All Agent Shorthands capabilities are design goals, not shipped functionality.

| Capability | Caveman | SLANG | Agent Toolkit | Agent Shorthands (proposed) |
|---|---|---|---|---|
| Compact human input | — | Partial | Yes | Yes |
| Compact agent output | Yes | — | — | Yes |
| Shared shorthand lexicon | — | — | Partial | Yes |
| Compositional grammar | — | Yes | — | Yes |
| Model independence | Yes | Yes | Partial | Yes |
| Personal dialects | — | — | Partial | Yes |
| Deterministic execution | — | Partial | — | Yes |

### Complementary architecture and positioning
- Agent Shorthands: compact human-to-agent intent notation.
- Caveman: concise agent-to-human output.
- TypeAgent: typed intent interpretation and routing.
- Agent Skills: portable execution procedures.

Focus on **Human-to-Agent Communication**, rather than competing as a general agent development framework. The potential differentiation is the combination of a portable human-facing lexicon, composition, domain extensions, and optional deterministic routing. No direct equivalent covering the whole proposed scope was identified in the preliminary discussion; this is not proof of novelty or market uniqueness.

### Validation before reuse
For each candidate, verify actual supported syntax, model/tool portability, execution policy, license, maintenance status, and exact revision. Record evidence links and distinguish verified features from unknowns. Compare user-defined commands, aliases and domain packs with the proposed core vocabulary. Evaluate existing parsers before building one. Do not adopt dependencies or claim competitive superiority until tested.

## Research limitations
This is a candidate list from the initial discussion, not a systematic or legally exhaustive originality review. No integration, empirical benchmark or license compatibility audit has been performed. Before borrowing code, verify repository availability, maintenance, exact features and licenses at pinned revisions. Prefer existing components where they fit; avoid importing a large framework solely to support a small dictionary.

## Naming
Former working name SEAL was dropped due to overlapping names; chosen repository is agent-shorthands. Trademark uniqueness is not established.
