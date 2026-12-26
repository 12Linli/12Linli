# OYOLO

I build tools for AI agents that need to decide when to act, verify
information, or ask for clarification. I study how those choices change when
verification is costly and acting on stale information can cause harm.

## Start here

- **[foldline](https://github.com/12Linli/foldline)** — checks ambiguous and
  nonexistent local times before a scheduling app or AI agent writes to a
  calendar. Try the
  [ambiguous time demo](https://12linli.github.io/foldline/?zone=America%2FNew_York&when=2026-11-01T01%3A30&lang=en)
  (2026-11-01 01:30 in New York happens twice), or see the
  [Python agent-tool example](https://github.com/12Linli/foldline/blob/main/examples/agent_tool.py).
- **[VoI-AgentBench](https://github.com/12Linli/VoI-AgentBench)** — a
  reproducible synthetic benchmark for deciding when to act, ask, or verify
  under an information budget, with deterministic baselines and
  [per-case results](https://github.com/12Linli/VoI-AgentBench/tree/main/results)
  that can be recomputed. It currently has no real LLM results.
- **[SkillSwap](https://github.com/12Linli/open-agentic-web-skillswap)** — a
  browser-local campus booking demo with intent checks and availability
  rechecks before booking. Try the
  [live demo](https://12linli.github.io/open-agentic-web-skillswap/) or run
  the [offline evaluation](https://github.com/12Linli/open-agentic-web-skillswap/blob/main/tests/eval.mjs);
  the evaluation uses simulated tool calls, not a real LLM.

## Other tools

- **[agent-permission-auditor](https://github.com/12Linli/agent-permission-auditor)**
  — offline, rule-based review of AI agent permission configurations, with
  CLI and SARIF output.
- **[cortensor-deadline-sentinel](https://github.com/12Linli/cortensor-deadline-sentinel)**
  — deadline triage under hard constraints (fee/KYC/red-line blockers).
- **[qnx-elf-guard](https://github.com/12Linli/qnx-elf-guard)** — host-side
  ELF hardening auditor with JSON/CI exit codes.
- **[aevum-escrow-invoice](https://github.com/12Linli/aevum-escrow-invoice)**
  — escrowed invoice payments gated by a state machine (testnet prototype).
- **[sprintguard](https://github.com/12Linli/sprintguard)** and
  **[phishlens](https://github.com/12Linli/phishlens)** — small deterministic
  safety/audit tools built for hackathons, each with tests.

## Research records

- **[LMMMO1](https://github.com/12Linli/LMMMO1)** — paper-table consistency
  checks and a separate ResNet-50 selective-classification pilot
  (verify-vs-act tradeoff).

## Research interests

- Trustworthy AI agents
- Decision-making under uncertainty
- Machine learning for combinatorial optimization
- Reinforcement learning and sequential decision-making
- Value of information and selective verification
- AI for scientific discovery

## Approach

Deterministic verification gates before irreversible agent actions, honest
status labelling (synthetic vs real-model results are never conflated), and
reproducible offline evaluation before headline claims.

## Contact

Please use GitHub issues on the relevant repository.
