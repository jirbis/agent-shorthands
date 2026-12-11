# Agent Shorthands

**Type less. Get more.**

**Less typing → Win.**

A free, open-source shorthand language for everyday AI conversations, designed to work across models and agents.

## Try it

Instead of typing:

> Summarize this document, identify the main problems and suggest the next three steps.

Type:

`sum problems? n3`

For developers:

> Review my code, find potential bugs, suggest improvements and record the findings in GitHub.

`rev bugs? opt? >> gh++`

GitHub updates require an authorized, configured destination. These are illustrative examples, not benchmark results.

| Shorthand | Intent |
|---|---|
| `why?` | Explain why |
| `p` | Make a plan |
| `s` | Report status |
| `alt?` | Find alternatives |
| `rec?` | Recommend an option |
| `n3` | Suggest three next steps |
| `short` | Make it shorter |
| `vs` | Compare |
| `fact?` | Verify facts |
| `cost?` | Estimate cost |

## One language, many domains

- **Universal Core**: everyday conversations, decisions, writing, learning and research; about 20–30 commands.
- **Developer Pack — extension #1**: coding, debugging, code review, Git/GitHub, testing, CI/CD and documentation. Examples: `rev bugs?`, `test?`, `gh++`.
- **System Engineering Pack — extension #2**: hardware, OS, networking, infrastructure, local AI and operations. Examples: `GPU? @Thor`, `RAM?`, `rca`.
- **Future packs**: business, research, management and personal workflows, based on demonstrated demand.

No programming experience should be required for the core. Natural language remains available at all times. Learn shortcuts incrementally, not a whole grammar upfront.

## Getting started

Read the [draft specification](SPEC.md), provide it to your agent as instructions, and try a few commands. Agents must respect existing permissions and distinguish actual tool results from estimates. No runtime is implemented yet; cross-model compatibility and time savings are hypotheses to test.

## Why

Repeatedly typing the same intentions creates friction. Shared shortcuts aim to reduce typing, mental effort and unnecessary clarification without sacrificing clarity or user control. This is not a new shell, model protocol or general-purpose agent framework.

See [strategy and positioning](STRATEGY.md), [related work](RELATED-WORK.md) and [roadmap](ROADMAP.md).

Apache-2.0. Contributions and feedback welcome. Draft specification; semantics may change.
