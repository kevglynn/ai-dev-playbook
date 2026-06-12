# Changelog

All notable changes to the playbook rules and scripts. Format: date, affected files, what changed.

Editions are dated (`YYYY-MM`). Methodology evolves organically — there is no API to break — so dates communicate "when this practice snapshot was created" more honestly than semver. The previous semver stream (`v1.x`) is preserved in historical entries.

## 2026-05-16 — 2026-05 edition (public release)

### Public release
- **LICENSE** (NEW): MIT license added. Repo is now MIT-licensed for open reuse.
- **VERSION**: Switched from semver (`1.2.0`) to dated edition (`2026-05`). Scripts continue to read the file as-is; `sync-rules.sh --version v2026-05` works against the corresponding git tag.

### Brand & URL canonicalization
- **README.md** opening: Rewritten from "AI-native development methodology — rules, skills, and scripts" parts-list framing to transformation framing ("Your coding agent does whatever you've taught it. This is the curriculum."). Matches WELCOME.md's practitioner voice. Install command moved above the agent-protocol discoverability story.
- **Canonical URL**: All public-facing files (README.md, QUICKSTART.md, AGENTS.md, scripts/playbook-init.sh, global-safety-net/*.md) now point at `https://github.com/kevglynn/ai-dev-playbook` as the primary clone URL. WELCOME.md was already using GitHub; this removes the split-brain.

### Scrubbed for public release
- **examples/** (DELETED): 8 internal-project scan analysis artifacts removed.
- **docs/** (8 files DELETED): Internal pitch/demo material removed — stringer-workflow-deck.html, ai-dev-game-presentation.html, org-agentic-dev-operating-model.html, solutions-tech-pod-agentic-dev-framework.html, ecosystem-integration.md, integration-faq.md, confluence-orientation-draft.md, demo-run-of-show.md.
- **docs/README.md, docs/governance.md, docs/adoption-guide.md**: Internal brand framing removed from kept docs.
- **PLAN.md, CHANGELOG.md, CODE_OF_CONDUCT.md, README.md**: Residual internal brand framing scrubbed from public-facing language while preserving historical truth in changelog entries.

### Why
The repo was already publicly readable on GitHub (mirror of Bitbucket) without a license and with internal entity names embedded in examples/, docs/, and prose. This edition makes the public repo intentionally public: licensed, scrubbed of internal references, and positioned for practitioners rather than as an internal-tool-that-leaked.

## 2026-05-08 — v1.2.0

### Rules
- **session-lifecycle.mdc** (NEW): Extracted mandatory session start/close protocol into its own rule. Agents must run `bd prime`, `bd show --current`, and `bd ready` at session start — no exceptions. TodoWrite, CreatePlan, TaskCreate, and markdown checklists are explicitly banned for task tracking by tool name. Knowledge capture (`bd remember`) is a mandatory session-close checkpoint. Addresses a regression where agents in bootstrapped projects were ignoring beads workflow entirely.
- **operating-model.mdc**: Session lifecycle section replaced with cross-reference to the new standalone rule. Anti-TodoWrite directive strengthened (names banned tools explicitly). Added "Mid-flight epic management" section: stuck/deferred children protocol, scope expansion guidance (split at >7 children), epic close now requires success criteria verification (not just child count). Fixed `bd create --graph` JSON example to match actual CLI schema (`nodes`/`edges`, not `epic`/`beads`).
- **bead-completion.mdc**: Epic close evidence policy strengthened — verify each success criterion is met by closed children's outcomes, create follow-up beads for unmet criteria.

### Scripts
- **playbook-init.sh**: Now installs `.github/pull_request_template.md` with `Assisted-by` AI disclosure section (required by the Agentic Covenant). Respects existing templates.
- **playbook-doctor.sh**: Detects beads projects missing from `~/.playbook-sync-targets` and emits specific warning ("rules will drift silently") with remediation pointing to `playbook-init.sh`. Previously gave a generic "not in sync targets" message that didn't connect to beads risk.

### Bug Fixes
- **auto-recall.sh**: Guards `provision-memory.sh` source call. When the helper is missing (partial install), now emits "Memory Bootstrap Failed" instead of falsely claiming "Memory System Bootstrapped." Stderr is clean (no "No such file" or "command not found" noise).
- **.gitignore**: Added `*.bak` patterns for `claude/rules/` and `sandbox/` directories. Removed 5 residual `.bak` files created by `sync-rules.sh`.

### Skills
- **skills/** (NEW): Shared skills library with `skills/README.md` explaining usage and contribution.
- **skills/brainstorming/SKILL.md**: Structured pre-implementation exploration — WHAT before HOW. Beads-integrated decision capture.
- **skills/systematic-debugging/SKILL.md**: Hypothesis-driven bug investigation. Prevents "change and pray" debugging. Integrates with pragmatic-tdd bug bead protocol.

### Docs
- **docs/adoption-guide.md** (NEW): Step-by-step guide for teams adopting the Agentic Covenant. Covers customization points (enforcement contact, rate limits, scope), PR template setup, CONTRIBUTING.md integration, and bulk rollout across sync targets.
- **templates/pull_request_template.md** (NEW): PR template with Summary, Changes, Test Plan, and AI Disclosure (Assisted-by) sections.

### Why
Agent transcript analysis across multiple projects (dolt, beads-to-linear, herald) revealed 0% compliance with `bd prime` at session start and complete extinction of `bd remember`. Root cause: the session lifecycle protocol was buried in a 200+ line operating-model rule suffering from context dilution (57KB+ across 10 rule files). Extracting it into a short, standalone rule with explicit tool bans is the structural fix. The epic management additions close gaps found during a formal spike (ai-dev-playbook-zdq) — stuck epics, scope creep, and mechanical close-without-verification were all real scenarios without guidance.

## 2026-04-27

### Beads v1.0.3 audit

- **No upgrade required:** Homebrew and GitHub latest are `bd` 1.0.3 (tag 2026-04-24). Audit focused on remediation, rule updates, and script adoption.
- **This repo:** Ran `bd doctor --fix --yes` (updated [.beads/.gitignore](.beads/.gitignore) and [.gitignore](.gitignore) per current bd templates; added `.beads-credential-key` to project root ignore). Ran `bd hooks install` for pre-commit / post-merge / pre-push (and related) shims.

### Rules

- **operating-model.mdc** (canonical in `cursor/rules/`, synced to `claude/rules/` and dogfood): Documented `bd ready --explain`; `bd ready` / `bd list` filtering with `--exclude-type` and `--exclude-label`; `bd ping` before `bd doctor --agent` in tool-failure recovery; per-milestone `bd prune --older-than 90d --dry-run` for long-lived repos.
- **Not adopted (noted for maintainers):** `bd rules audit` / `bd rules compact` target ad-hoc Claude rule trees; this playbook keeps `sync-rules.sh` as the canonical path. `BD_JSON_ENVELOPE=1`, `bd batch`, and `bd gate create` remain optional — revisit when scripting or coordination patterns need them.

### Scripts

- **playbook-init.sh:** After beads init, runs `bd hooks install` by default (idempotent if hooks already present). New flag `--no-hooks` to skip. Help text and summary updated.
- **playbook-doctor.sh:** Beads section runs `bd ping` before `bd list`; warns when recommended git hooks are missing (`bd hooks install`).

### Docs

- **QUICKSTART.md:** Documents default hook installation and `--no-hooks`.
- **README.md:** `playbook-init.sh` row notes default `bd hooks install` and `--no-hooks`.

### Upstream behavior (no playbook change needed)

- **Dolt auto-push** is off by default in recent beads; session-close still uses explicit `bd dolt pull && bd dolt push` where a remote exists.

## 2026-04-23

### Rules
- **agent-identity.mdc**: Added "Self-correction protocol" section with a mechanical banned-token scan (time units, team-size claims, schedule framing, estimation verbs) and an explicit "not regressions" list (historical facts, product/API behavior, quoted references, agent-process units) so the rule can be enforced as a deterministic post-write check rather than a vibe. Inline-correction protocol added — no length apologies, just fix and continue. Propagated to all three copies: `cursor/rules/` (canonical), `.cursor/rules/` (dogfood), `claude/rules/` (generated via `sync-rules.sh --format claude --local`).
- **bead-completion.mdc**: New "Do not defer AC verification" subsection under "Evidence policy." Names the anti-pattern (IOU close reasons like "will be re-verified in the PR manual-check pass") as equivalent to un-verified ACs, and enumerates the four legitimate handling paths when a manual step cannot be done in the current session (do it now, leave in_progress, block, or split to a follow-up bead that exists at close time). Sourced from a field incident where a Swift closed-range bug reached production because a bug bead closed with an AC marked "will be re-verified" and a second crash site was never scanned for.
- **beads-quality.mdc**: Extended anti-pattern #6 (Evidence-free closes) with explicit examples of IOU phrases ("will be verified later," "deferred to PR review," "to be re-checked during integration") and a pointer to the new `bead-completion.mdc` subsection for the four legitimate alternatives. Rule now names the pattern colleagues actually regress toward.
- **pragmatic-tdd.mdc**: Added step 5 to "Bug beads — test first, always" — after writing the reproducing test and fix, scan the codebase (`rg`/`grep`) for the bug pattern class, not just the specific line. Fix every matching site or file follow-up beads before closing. Added entry #5 to the "Zero-signal test taxonomy" — helper-only tests that skip the original callsite. Testing an extracted helper in isolation does not prove the fix reaches the callsite that triggered the bug (especially when the callsite inlines the pattern rather than calling the helper). Both additions sourced from the same field incident as the `bead-completion.mdc` change: helper-only test suite was 10/10 green while a second crash site went unexercised.

### Scripts
- **install-global-safety-net.sh**: New — one-time per-machine install of a condensed `agent-identity` block into `~/CLAUDE.md` and a paste-ready snippet for Cursor's Global Preferences user rule. Idempotent write (marker-delimited, `<!-- BEGIN/END ai-dev-playbook:agent-identity -->`), pure-bash block management (BSD-awk-safe), supports `--check` and `--uninstall`. Solves the "fresh repo without bootstrapping reverts to human-hour estimates" regression by giving the principle a per-machine home that survives missing `.cursor/rules/`.
- **playbook-doctor.sh**: Added "Global safety net" check section — delegates to `install-global-safety-net.sh --check` and warns (not fails) if the block is missing or stale. Keeps doctor as the single pane of glass for "is my setup complete?"

### Docs
- **README.md**: Added `install-global-safety-net.sh` to the scripts table. Updated `playbook-doctor.sh` row to mention the new check.
- **QUICKSTART.md**: New "One-time: install the global safety net" section explaining the workspace-scoping gap honestly and pointing at the installer. Positions the safety net as per-machine belt-and-suspenders for the per-repo `agent-identity.mdc`.
- **CONTRIBUTING.md**: New "Rule change intake — field lessons" section formalizing how incidents from any repo flow into playbook rule changes. Codifies five intake terms (universal form, project-specific patterns stay in the originating repo's `bd memories`, proposal-first, technical attribution in CHANGELOG, tooling enforcement as a separate track) and a rule-worthy vs memory-worthy decision table with examples. Formalizes the ad-hoc pattern that earlier PRs followed instinctively.
- **docs/proposed-upstream/bd-close-iou-refusal.md**: New — draft feature proposal for the upstream `beads` project to add runtime enforcement of the "no IOU close reasons" policy. Complements the `bead-completion.mdc` rule by proposing that `bd close` scan close reasons for IOU phrases and prompt/refuse. Rule-level policy + tool-level enforcement is the two-layer defense; this artifact captures the tool-level half so it can be filed against the beads project when the operator chooses.

### Why
The per-repo `agent-identity.mdc` rule has exactly one failure mode: it doesn't apply where it isn't installed. Caught the regression live in a fresh repo (`xmr-games`) where the agent reverted to "this will take N weeks with one developer" framing within a single response. The Tier 3 hardening (banned-token scan) makes the rule more robust where it is installed; the Tier 1 global safety net (installer + doctor integration) closes the gap where it isn't. Colleagues get Tier 3 automatically via `sync-rules.sh`; Tier 1 is an opt-in one-liner per machine with doctor visibility.

## 2026-04-21

### Governance
- **CODE_OF_CONDUCT.md**: New — adopts The Agentic Covenant v1.0, the first Code of Conduct for human-agent collaboration (upstream: gastownhall/beads). Lightly customized for project context.
- **docs/governance.md**: New — comprehensive guide connecting governance to the playbook. Positions the four-layer stack (governance + discipline + onboarding + tooling) as thought leadership. Explains Agentic Covenant principles, ZFC alignment, and adoption guide for project repos.
- **docs/blog-agentic-covenant.md**: New — draft blog post "Every Project Is Writing the Same AI Policy From Scratch." Positions the Agentic Covenant as the answer to defensive AI policies. Ready for Medium/LinkedIn publishing.
- **docs/illustrations/ai-policy-landscape.html**: New — standalone browser diagram of the AI policy spectrum (BAN→GOVERN) for article screenshots; `?light=1` for light background. **docs/illustrations/README.md** explains usage.
- **docs/blog-medium.md** / **docs/blog-linkedin.md**: Publishing notes — landscape figure via HTML screenshot, not generative image tools.

### Docs
- **docs/ecosystem-integration.md**: Added Agentic Covenant as the governance layer atop the three-repo ecosystem diagram. Updated "how they fit together" to include governance.
- **docs/concepts.md**: Governance is now the fifth component (was four). Added section explaining operator accountability, understanding over authorship, and disclosure safe harbor.
- **docs/executive-summary.md**: Added "Governed" as a fourth design principle, with link to governance docs.
- **CONTRIBUTING.md**: Added Code of Conduct section referencing the Agentic Covenant.
- **README.md**: Added CODE_OF_CONDUCT.md and docs/governance.md to documentation table.
- **PLAN.md**: Added workstream 8 (Governance and thought leadership) documenting all new artifacts, cross-references with beads, and next steps.
- **docs/confluence-orientation-draft.md**: Added governance section (Agentic Covenant), updated "four components" to "five components," added governance guide to learn-more links.

### Scripts
- **playbook-init.sh**: Now copies CODE_OF_CONDUCT.md from the playbook into the project during setup. Respects existing files (no overwrite). Summary now shows Agentic Covenant as an installed artifact.
- **playbook-doctor.sh**: New "Governance" check validates CODE_OF_CONDUCT.md is present and contains "Agentic Covenant." Warning (not failure) if missing — governance is recommended, not required.

## 2026-04-19

### Rules
- **operating-model.mdc**: Fixed broken `bd human <id>` command → `bd tag <id> human` (bd human is a subcommand group, not a direct-flag command; tagging adds the human label that `bd human list` queries). Clarified `bd update --claim` as atomic preferred form (sets assignee + in_progress in one operation). Replaced `Run bd setup <tool> once per project` with explicit guidance — skip for playbook-initialized projects, use only for standalone beads. Added "Machine-readable output" section (`--json`, `--flat` for scripting). Added "Quick capture" (`bd q`) and "Aliases" (`bd done`, `bd view`, `bd new`). All changes applied across .cursor/rules, cursor/rules, sandbox, and claude/rules copies.

### Docs
- **sandbox/WALKTHROUGH.md**: Added "Verify before continuing" gate after setup — tells users to run `bd list` and confirm `.beads/` is working before starting exercises. Prevents agents from falling back to unstructured mode if init failed.
