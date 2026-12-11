# Agent Shorthands

**Speak less. Mean more.**

A compact, human-readable, model-independent language for expressing intent to AI agents. Less prompting. More engineering.

| Command | Intent |
|---|---|
| `p` | Propose a plan |
| `s` | Report status |
| `GPU? @Thor` | Inspect GPU status on a named host |
| `oss?` | Find existing open-source solutions |
| `orig?` | Assess originality and prior art |
| `vp:marketing` | Evaluate from a marketing viewpoint |
| `gh++` | Persist relevant discussion and decisions in GitHub |
| `block? n3` | Identify blockers and recommend three next steps |

## Why
Long prompts repeatedly express the same operational intentions. A shared, composable vocabulary reduces human attention cost and can route exact commands without invoking a language model. Unlike application-specific slash commands, this is intended as a portable human–agent convention, not a shell or a new model protocol.

## Getting started
Read [the draft specification](SPEC.md), provide it to your agent as instructions, and try the examples. Agents must respect existing permissions and distinguish actual tool results from estimates. No runtime is implemented yet; compatibility and token savings are hypotheses to test.

## Project
The initial audience is software engineers, SREs, system engineers and AI power users. Future domain dictionaries may serve research, management and business. See [related work](RELATED-WORK.md) and [roadmap](ROADMAP.md).

Contributions and feedback welcome through GitHub issues. Draft v0.1; command semantics may change.
