# Roadmap

## P0 — Universal Core (MVP) and Developer Pack (extension #1)
- [x] Public repository, README, draft specification, Apache-2.0 license.
- [ ] Validate ~25 universal commands with ordinary AI users and developers; prioritize discoverability and everyday usefulness. Prioritize software developers and coding agents as the first optional pack. Preserve system engineering vocabulary for extension #2.
- [ ] Publish separate versioned core and developer dictionaries; prepare the system engineering dictionary as a second extension (YAML/JSON), stable intent IDs, examples and policy metadata.
- [ ] Add AGENTS.md or a portable skill that teaches the vocabulary without requiring a runtime.
- [ ] Verify related projects and identify reusable components.

## P1 — Evidence
- [ ] Test ChatGPT, Claude Code, Codex, and at least one small local model under controlled conditions.
- [ ] Compare natural-language baseline and shorthand with the same task/context/tool set.
- [ ] Measure intent/target accuracy, task success, unsafe execution attempts, input token counts, latency and clarification rate; record model versions and settings.
- [ ] Include single, composed, ambiguous, unknown and quoted/injected commands. Read-only commands must not cause writes. Explicit scoped updates must not touch unrelated resources.
- [ ] Measure human learning effort, typing/interaction time, task success and repeated use with both nontechnical and technical participants. Do not assume fewer characters equals fewer tokens.
- [ ] Publish results, failures, fixtures and reproducible methodology.

## P2 — System Engineering Pack (extension #2)
Validate hardware, OS, networking, diagnostics, infrastructure and local AI commands on real systems. Reuse shared intent definitions and apply permission checks. ASGARD is a potential pilot, not a dependency.

## P3 — Optional interpreter
Implement a small deterministic parser/router only if evaluation shows value. Route exact read-only commands to tools through an authorization gate; fall back to LLM for complex/contextual intent. Evaluate TypeAgent and OpenSRE patterns first. Use ASGARD as a potential pilot, without making ASGARD a dependency.

## P4 — Community and domain packs
Expand the Developer and System Engineering packs and test demand for research, business, management and personal dictionaries; namespaced extension mechanism, contribution and conflict resolution conventions. Consider a personal dictionary editor and enterprise distribution only after evidence of demand.

## Marketing
Category: everyday human–AI shorthand. Main headline: Type less. Get more. Campaign hook: Less typing → Win. Lead with understandable before/after examples for everyday users and developers, not unproven performance claims. Broad target: regular AI users; early validation cohorts: developers and nontechnical AI power users. See [STRATEGY.md](STRATEGY.md). No trademark or product-market-fit claims yet.

## Non-goals
Not a new agent framework, shell, model-to-model protocol, or permission bypass. No mandatory gateway or vendor lock-in. Avoid premature implementation.
