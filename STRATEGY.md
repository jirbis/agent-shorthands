# Product strategy

## Decision
Agent Shorthands is an everyday human-to-AI communication language, not primarily a systems engineering language. Reduce repetitive typing and cognitive effort without sacrificing accuracy or control.

**Type less. Get more.**

Campaign hook: **Less typing → Win.**

## Product layers and order
| Layer | Audience | Examples |
|---|---|---|
| Universal Core | Any regular AI user | `why?`, `sum`, `p`, `alt?`, `rec?`, `n3`, `short` |
| Extension #1: Developer Pack | Software developers, coding-agent users | `bugs?`, `diff?`, `test?`, `gh++`, `pr?` |
| Extension #2: System Engineering Pack | System engineers, DevOps/SRE, AI infrastructure operators | `GPU?`, `RAM?`, `svc?`, `rca`, `cluster?` |
| Future extensions | Other professional and personal domains | Based on validated demand |

Developers are the first specialized audience; system engineering is the second. Both build upon the same universal vocabulary. Keep shared semantics stable, avoid requiring professional vocabulary for everyday use, and support mixed shorthand/natural-language requests.

## Marketing demonstrations
Everyday: "Summarize this document, identify the main problems and suggest the next three steps." → `sum problems? n3`.

Developer: "Review my code, find potential bugs, suggest improvements and record findings in GitHub." → `rev bugs? opt? >> gh++`.

Examples demonstrate intent, not guaranteed compatibility or equivalent performance. External writes require permission and a known destination.

## Validate before scaling
- Start with approximately 25 useful universal commands.
- Test comprehension, time-to-task, clarification rate and learning effort with nontechnical users and developers; compare with ordinary prompts.
- Publish Developer Pack first, then System Engineering Pack.
- Make the dictionary portable across models using instructions/skills before building an optional runtime.
- No reliable adoption percentage for systematic shorthand is available. Do not market speculative market-size figures as measured data.
- Prefer clear before/after demonstrations to DSL jargon. Build further extensions and tools only after evidence of demand.

## Differentiation
Human-facing shorthand, compositional intent notation, portable core and optional domain packs. This is a positioning hypothesis, not a proven originality or product-market-fit claim. See RELATED-WORK.md.
