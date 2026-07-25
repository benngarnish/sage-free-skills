# Three free skills for better AI reasoning

These are inspectable methods for AI agents, not an application or an opaque prompt pack. Each skill is a small, readable `SKILL.md` file you can copy into a compatible agent and adapt to your own workflow.

## The skills

### Prompt Refiner

[Prompt Refiner](skills/prompt-refiner/SKILL.md) turns vague requests into executable briefs without silently filling material gaps. Use it when a request is broad, underspecified or repeatedly produces generic output. Try: "Refine this prompt so an AI can produce a useful customer briefing."

### Decision Framer

[Decision Framer](skills/decision-framer/SKILL.md) separates the real decision from noise, then compares realistic options against explicit criteria and uncertainty. Use it when a choice feels stuck or a team is circling a decision. Try: "Help me frame whether we should build this internally, buy a tool, or wait."

### Meeting to Actions

[Meeting to Actions](skills/meeting-to-actions/SKILL.md) converts meeting notes into confirmed decisions, accountable actions, deadlines and open questions without upgrading discussion into commitments. Use it after calls, workshops or planning sessions. Try: "Turn these meeting notes into decisions and actions with owners and dates."

## Install

Copy a skill directory into your agent's skills location. These examples are safe copies that retain each skill's directory structure. Agents differ, so consult your agent's skill-directory convention if it differs from the example.

### Claude Code

For a user-level Claude Code skill, copy the directory into `~/.claude/skills`:

```bash
mkdir -p ~/.claude/skills
cp -R skills/prompt-refiner ~/.claude/skills/
```

### Codex

For a user-level Codex skill, copy the directory into `~/.codex/skills`:

```bash
mkdir -p ~/.codex/skills
cp -R skills/prompt-refiner ~/.codex/skills/
```

### Other compatible agents

Copy the selected skill directory to the skill location documented by your agent:

```bash
cp -R skills/decision-framer /path/to/your-agent-skills/
```

Compatibility depends on the agent's skill format and directory convention. Consult its documentation before assuming these skills will load unchanged.

## Try them

Start a new conversation in an installed compatible agent and use natural language. For example:

```text
Use the prompt refiner to turn this rough request into a precise prompt.
```

The methods are deliberately compact. Read the linked `SKILL.md` before changing one, then adjust it for your domain and constraints.

## What these skills do not include

These files are isolated methods. They do not include automatic routing, persistent memory, a knowledge vault, continuity workflows, account context or connected integrations.

## Want the connected system?

Sage Orchestrator is the £59 connected system. It adds automatic method routing, persistent local memory, a knowledge vault, continuity workflows and 14 additional methods. The free skills remain useful on their own, while the connected system is designed to select and carry those methods across ongoing work.

Explore Sage Orchestrator: https://sage.aiskillspack.com/?utm_source=github&utm_medium=repository&utm_campaign=sage_free_skills#plans

## Licence

Released under the [MIT License](LICENSE).
