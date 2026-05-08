# Shared Skills Library

Curated agent skills that work with any project bootstrapped by the ai-dev-playbook. Each skill teaches an agent a structured approach to a recurring task.

## Available Skills

| Skill | Purpose | Triggers |
|-------|---------|----------|
| [brainstorming](brainstorming/SKILL.md) | Explore WHAT to build before HOW | "let's brainstorm", ambiguous feature requests, multiple valid approaches |
| [systematic-debugging](systematic-debugging/SKILL.md) | Hypothesis-driven bug investigation | "debug this", "why is this broken", unexpected failures, failed fix attempts |

## How to Use

### Cursor

Add the skill path to your Cursor agent skills configuration, or reference it directly:

```
Read /path/to/ai-dev-playbook/skills/brainstorming/SKILL.md
```

### Claude Code

Skills in `~/.claude/skills/` are auto-discovered. To use a playbook skill, symlink it:

```bash
ln -s ~/ai-dev-playbook/skills/brainstorming ~/.claude/skills/brainstorming
```

Or reference it directly in a conversation by asking the agent to read the SKILL.md file.

## Contributing a Skill

### What makes a good shared skill

- **Universally applicable** — useful across most projects, not domain-specific
- **Structured process** — teaches a repeatable method, not just tips
- **Beads-integrated** — works with the playbook's beads workflow where relevant
- **Proven** — based on patterns that have demonstrably improved outcomes

### Skill format

Each skill lives in `skills/<skill-name>/SKILL.md` with this structure:

```markdown
---
name: skill-name
description: One-paragraph description including trigger phrases.
---

# Skill Name

[What this skill does — 1-2 sentences]

## When to Use This Skill
[Conditions that trigger this skill]

## Core Process
[The structured method, with clear phases/steps]

## Anti-Patterns
[Common mistakes this skill prevents]
```

Reference files (if needed) go in `skills/<skill-name>/references/`.

### Submission checklist

- [ ] SKILL.md follows the format above
- [ ] Description includes trigger phrases
- [ ] "When to Use" includes skip conditions (when NOT to use)
- [ ] Process is structured with clear phases
- [ ] Anti-patterns section exists
- [ ] No domain-specific assumptions (works for any project)
