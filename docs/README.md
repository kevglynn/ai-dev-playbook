# Docs — Orientation

Start here. This folder contains the summaries, concept guides, and reference material for the ai-dev-playbook operating model.

## Reading order

If you're new to this, go in this order:

| # | Document | What it is | Time |
|---|----------|-----------|------|
| 1 | **[Core Concepts](concepts.md)** | Why the playbook exists and how beads, rules, Planner/Executor, and the scratchpad work together. Read this first if you want the "aha moment" before setup. | ~5 min |
| 2 | **[FAQ](faq.md)** | Common questions from real adopters — Cursor vs Claude, multiple agents, what is a bead, how to migrate. Start here if you're feeling behind. | ~5 min |
| 3 | **[Quick Start](../QUICKSTART.md)** | Set up the playbook in your project (one command or manual steps). | ~5 min |
| 4 | [Executive Summary](executive-summary.md) | One-page written summary of the org-scale operating model. Good for async review or sharing with leadership. | ~5 min |
| 5 | [Governance](governance.md) | The Agentic Covenant — how humans and agents share accountability when both can write code. | ~5 min |

## Reference

| Document | What it is |
|----------|-----------|
| [Core Concepts](concepts.md) | The five components (beads, rules, Planner/Executor, scratchpad, governance) and how they work together. |
| [FAQ](faq.md) | Common questions from real adopters: Cursor vs Claude, multiple agents, what is a bead, setup migration, stealth mode. |
| [Glossary](glossary.md) | Plain-English definitions of all terminology: beads, ACs, stringer, lottery risk, hotspots, orchestration, etc. |
| [Rule Effectiveness Scorecard](rule-effectiveness-scorecard.md) | Measuring whether rule changes improve agent behavior. Session scorecard, baseline protocol, experiment template. |
| [Adoption Guide](adoption-guide.md) | How to roll the playbook out across a team or organization. |
| [Blog: The Agentic Covenant](blog-agentic-covenant.md) | Thought-leadership essay on shared accountability between humans and agents. |

## Key concepts (30-second version)

**Beads** — Structured work items with dependencies and acceptance criteria. Agents produce them (decomposition) and consume them (execution). A contract, not a ticket.

**Agent Rules** — Enforced standards that cascade from org → team → repo. Test discipline, AC verification, evidence-based completion. Portable markdown — works with any AI tool.

**Stringer** — Scans git history for risk signals (churn, lottery risk, TODOs, duplication, vulnerabilities). Codebase archaeology. Hundreds of signals go through human triage and become a handful of real work items.

**Crawl / Walk / Run** — Maturity model. Crawl = agent decomposes + executes within guardrails, human reviews. Walk = agents handle low-risk work autonomously with CI gates. Run = constrained autonomy with orchestration infrastructure. Phases are earned by evidence, not by calendar.

**Risk classification** — Gates agent autonomy. Axes: impact, complexity, scope, test coverage, novelty, ambiguity. Low-risk = CI gate only. Medium = human spot-check. High = mandatory human review.
