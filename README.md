# skill-honer

A skill for creating, improving, or reviewing agent skills, then challenging authoring work with independent reviewers when the user asks or the task warrants it. Review-only requests stay read-only. The review depth follows the task and the user's instructions.

## Install

Clone this repository and enter its directory. From there, run the Codex and Claude Code commands you need; both can use this same clone.

```sh
git clone https://github.com/why-el/skill-honer.git
cd skill-honer
```

**Codex, for your user account:**

```sh
mkdir -p ~/.codex/skills/skill-honer
cp skills/skill-honer/SKILL.md ~/.codex/skills/skill-honer/SKILL.md
```

**Claude Code, for your user account:**

```sh
mkdir -p ~/.claude/skills/skill-honer
cp skills/skill-honer/SKILL.md ~/.claude/skills/skill-honer/SKILL.md
```

Start a new agent session if the skill does not appear immediately. For project-only use, copy `skills/skill-honer/` into `.agents/skills/` for Codex or `.claude/skills/` for Claude Code in the target project.
## Required dependency: AI Tropes

This skill uses the separate [`ai-tropes-scan`](https://github.com/alanmarcero/ai-tropes-scan) skill to review final skill and README prose. Install it in each agent environment from the directory where you want the clone created. It is not bundled here; the upstream repository is the source of that skill.

```sh
git clone https://github.com/alanmarcero/ai-tropes-scan.git
mkdir -p ~/.codex/skills/ai-tropes-scan ~/.claude/skills/ai-tropes-scan
cp ai-tropes-scan/SKILL.md ~/.codex/skills/ai-tropes-scan/SKILL.md
cp ai-tropes-scan/SKILL.md ~/.claude/skills/ai-tropes-scan/SKILL.md
```

The skill tells the agent to use AI Tropes before finalizing prose. If the dependency is unavailable, it must say so rather than claim it ran. The upstream skill is kept separate because this repository does not redistribute it.
