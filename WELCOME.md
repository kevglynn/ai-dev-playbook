# Welcome — From Returning Coder to Agent-Native Builder

You used to ship code. You've been away. You don't have time to relearn everything from scratch — you want a sensei that accelerates the rate of learning by orders of magnitude.

That's what this is. **This doc is the intake. Your agent is the sensei.** The repo's rules and skills have already taught the agent how to teach you. Your job is to show up and follow the order.

## Two ground rules for the rest of this onboarding

1. **Claim novice status, out loud.** You haven't coded in years. Don't pretend otherwise — it slows everything down. Say *"explain like I haven't coded in 5 years"* without shame. The rules in this repo have already told your agent to expect exactly this and to meet you there. Asking basic questions does not cost you respect; pretending you remember does.

2. **Trust the order.** The steps below are sequenced for a reason. **Step 3 (the sandbox) is the inflection point** — where everything before it clicks into place. Don't skip it. Don't tell yourself you'll come back to it. You won't, and the rest of the onboarding will land at half-strength.

After your first guided session, you'll see the loop. After a handful of working sessions, it'll feel natural. Promise.

---

## Step 1 — Get the tools (one-time setup)

You need three things on your machine:

1. **A coding agent IDE.** Pick one to start:
   - **[Cursor](https://cursor.com)** — desktop app for Mac/Windows/Linux. Easiest if you want to see the agent edit files in real time. **Start here if you're unsure.**
   - **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** — terminal-based agent. Great if you live in the CLI.
   - You can have both later. They share this playbook's rules.

2. **`git`, `node`/`npm` (optional), and `brew`.** If you have an old developer Mac, you probably already have these. If `brew` is missing, install it from [brew.sh](https://brew.sh). Your agent can debug install errors — just paste them in chat.

3. **`bd` (beads)** — the task tracking tool agents use here:
   ```bash
   brew install beads
   ```

Then clone this playbook and run the per-machine setup:

```bash
git clone https://github.com/kevglynn/ai-dev-playbook.git ~/ai-dev-playbook
bash ~/ai-dev-playbook/scripts/install-global-safety-net.sh
bash ~/ai-dev-playbook/scripts/install-aliases.sh
```

Both installers are safe for agents to run on your behalf. **If anything fails, that's your first agent-as-sensei exercise.** Paste the error into a chat with your agent and ask: *"Walk me through fixing this. Explain as you go — I'm rusty."* Don't debug it yourself. The whole point is to feel what it's like to have the agent do the work while you learn.

---

## Step 2 — Open the playbook in your IDE and ask the agent to acclimate you

Open the `~/ai-dev-playbook` folder in Cursor (or `cd ~/ai-dev-playbook && claude` for Claude Code), start a new chat, and paste this prompt:

> I'm new to this playbook and to agent-native development. I used to be a proficient coder but I've been away for years.
>
> Please:
> 1. Read `README.md`, `QUICKSTART.md`, `docs/concepts.md`, and the rule files in `cursor/rules/` (or `claude/rules/`).
> 2. Give me a guided tour: what is this repo for, what loop will I be working in day-to-day, and what are the 5–6 concepts I need to internalize?
> 3. At the end, quiz me with 3 plain-English questions so I can check my understanding.
> 4. Suggest the best next prompt I should send you to keep learning.

Take your time reading the response. Ask follow-ups. If something is jargon, ask: *"Explain that like I haven't coded in 5 years."*

You're not trying to memorize anything. You're building intuition for the loop.

---

## Step 3 — Do the hands-on sandbox (the most important step in this guide)

> **Do not skip this.** This is the inflection point. Reading about agent-native development versus *watching the agent plan a task, write a failing test, implement, and close with evidence on your machine* — those are different universes. Every other step in this guide assumes you've done this one.

The repo ships with a throwaway practice project for exactly this purpose. `sandbox/README.md` describes it as a ~45-60 minute exercise:

```bash
cd ~/ai-dev-playbook/sandbox/project
bash ~/ai-dev-playbook/scripts/playbook-init.sh --tool cursor --stealth
```

Then open that folder in your IDE and follow [`sandbox/WALKTHROUGH.md`](sandbox/WALKTHROUGH.md). The code is trivial on purpose — the point is the *workflow*. You'll watch the agent plan, claim tasks, write tests first, implement, and close with evidence.

When you finish, you'll know what "Planner mode", "Executor mode", "beads", and "scratchpad" actually mean — because you'll have used all of them, not read about them.

---

## Step 4 — Start your own project

Now that the sandbox has put the loop in your hands, apply it to something you actually care about. Paste this prompt into a fresh chat:

> I want to start a new project: **[describe what you want, e.g. "a CLI that tracks the books I'm reading" or "a small web app that does X"]**.
>
> Walk me through:
> 1. Where to create the project folder (which directory) and what to name it.
> 2. How to bootstrap it with this playbook — which `playbook-init.sh` flags should I use and why?
> 3. Which tool you recommend (Cursor or Claude Code) for this kind of project.
> 4. Whether we should start with a design doc, jump straight to beads, or do a quick spike first. Justify the choice using the rules in this playbook.
> 5. The next 3 prompts I should send you, in order.
>
> Don't implement anything yet — just plan and explain. I'll say "go" when I want execution to start.

Follow the agent's tips. It will create beads (tasks with acceptance criteria), maybe a design doc, and tell you the next prompt to run.

---

## Step 5 — Your day-to-day loop

Each working session, in order:

1. **Start the session** —
   > "Run `bd prime` and tell me what's in progress and what's ready to work on. Anything blocked needing my input?"

2. **Pick the next task** —
   > "Show me the top-priority ready bead. What are its acceptance criteria? Anything that needs clarification before we start?"

3. **Execute** —
   > "You're in Executor mode. Implement bead <ID>. Follow `pragmatic-tdd`. Show me the test output before you close the bead."

4. **End the session** —
   > "Anything worth `bd remember`-ing from this session? Commit and push the work with a clean message, then summarize what's done and what's left."

That's the whole loop. Most days are 2–3 cycles of #2 → #3.

---

## Step 6 — Prompts to keep in your back pocket

Bookmark these. They unstick you fast:

| When you... | Say this |
|---|---|
| Don't know what to do next | *"What's ready in `bd ready`? Show me everything blocked too, and tell me what I should pick up next."* |
| Don't understand the agent's plan | *"Walk me through this plan as if I were a senior engineer hearing it for the first time. What's the risk?"* |
| Want to make sure you're following the playbook | *"Audit my workflow on this bead. Is there anything I'm missing per the rules in `.cursor/rules/` (or `.claude/rules/`)?"* |
| Are nervous about a change | *"Before I let you do this, summarize the blast radius and the rollback plan in plain English."* |
| Want a deeper review | *"Run a Tier 1 multi-agent review on these changes. Use `code-reviewer`, `architect-reviewer`, and `simplify` lenses. Then triage findings as Critical / Important / Minor."* |
| Forgot a command | *"Remind me how to <do X> using `bd` and the playbook. One example, no theory."* |
| Are stuck and don't know why | *"I'm stuck on <X>. Run `bd doctor --agent`, `git status`, and `bd show --current`, then tell me what you see."* |
| Hit a confusing error | *"Here's the error: <paste>. Explain what's happening, what you'd try first, and the safest order to try things."* |
| Want a knowledge check | *"Quiz me on the last bead we closed. 3 questions about why we did it the way we did."* |

---

## Step 7 — Habits that make you dangerous (in the good way)

Build these reflexes:

- **End every chat with:** *"What's the best next prompt for me?"* — the agent will hand you the next move.
- **Before a big change:** *"Plan first. Don't implement until I say go."* — separates thinking from doing.
- **When you feel out of depth:** *"Which concept from this playbook applies here? Explain it like I'm rusty."* — uses the agent as your refresher tutor.
- **When the agent does something that seems off:** *"Why did you do that? Cite the rule it came from."* — keeps the agent accountable to the playbook.
- **At the end of a working session:** *"Commit, push, and tell me what changed and what's left."* — no orphaned work.

---

## Step 8 — When you want to go deeper

Read in this order, on your own time:

- [`docs/concepts.md`](docs/concepts.md) — The *why* and the 5 components.
- [`docs/glossary.md`](docs/glossary.md) — Plain-English definitions of every term you'll hear.
- [`docs/faq.md`](docs/faq.md) — Real questions from real adopters.
- [`QUICKSTART.md`](QUICKSTART.md) — All setup flags and options.
- [`README.md`](README.md) — Repo structure, what's in each folder.

You don't need to read these to get going. They're there when you have a *specific* question.

---

## A note on what's different about coding now

If you stepped away around 2018-2022, here's the shift:

- **You're not the typist anymore.** You're the director and reviewer.
- **The agent has memory** — beads, scratchpad, `bd remember`. It can pick up where it left off, even across sessions, even across machines.
- **Quality comes from structure, not heroics.** The rules in this repo make agents follow good engineering practice automatically. You enforce them by reading the agent's output, not by writing every line yourself.
- **You don't need to know everything.** You need to know enough to evaluate what the agent shows you. If you can read the diff and ask one good follow-up question, you're effective.

You'll feel rusty at first. That's expected. Lean into the agent. Ask "explain like I'm rusty" liberally. The reasoning muscles come back faster than the typing ones.

---

## You're set

Open Cursor (or Claude Code), point it at this repo, and paste the Step 2 prompt. Everything else flows from there.

Welcome back.
