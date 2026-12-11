# Roadmap

## P0 — Portable dictionary (MVP)
- [x] Public repository, README, draft specification, Apache-2.0 license.
- [ ] Review meanings and operator collisions with real users; keep the core to ~25 commands.
- [ ] Publish a versioned machine-readable dictionary (YAML/JSON), stable intent IDs, examples and policy metadata.
- [ ] Add AGENTS.md or a portable skill that teaches the vocabulary without requiring a runtime.
- [ ] Verify related projects and identify reusable components.

## P1 — Evidence
- [ ] Test ChatGPT, Claude Code, Codex, and at least one small local model under controlled conditions.
- [ ] Compare natural-language baseline and shorthand with the same task/context/tool set.
- [ ] Measure intent/target accuracy, task success, unsafe execution attempts, input token counts, latency and clarification rate; record model versions and settings.
- [ ] Include single, composed, ambiguous, unknown and quoted/injected commands. Read-only commands must not cause writes. Explicit scoped updates must not touch unrelated resources.
- [ ] Measure human learning effort and repeated-task time; do not assume fewer characters equals fewer tokens.
- [ ] Publish results, failures, fixtures and reproducible methodology.

## P2 — Optional interpreter
Implement a small deterministic parser/router only if P1 shows value. Route exact read-only commands to tools through an authorization gate; fall back to LLM for complex/contextual intent. Evaluate TypeAgent and OpenSRE patterns first. Use ASGARD as a potential pilot, without making ASGARD a dependency.

## P3 — Community and domain packs
Engineering, research, business, management and personal dictionaries; namespaced extension mechanism, contribution and conflict resolution conventions. Consider a personal dictionary editor and enterprise distribution only after evidence of demand.

## Marketing
Category: human–agent interaction language. Tagline: Speak less. Mean more. Lead with before/after examples, not unproven performance claims. First audience: engineers, SREs, AI power users. No trademark or product-market-fit claims yet.

## Non-goals
Not a new agent framework, shell, model-to-model protocol, or permission bypass. No mandatory gateway or vendor lock-in. Avoid premature implementation.
