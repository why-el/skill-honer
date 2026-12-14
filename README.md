# skill-honer

Have a skill idea, a rough draft, or an existing skill you want a second opinion on? `skill-honer` helps turn the goal into clear instructions and checks whether an agent can follow them on realistic requests. Tell it whether you want feedback or a rewrite. When a skill is tricky or easy to misuse, it can bring in independent reviewers to try it out.

## Install

Clone this repo, then copy the skill folder into the directory your agent uses.

```sh
git clone https://github.com/why-el/skill-honer.git
cd skill-honer
```

For Codex:

```sh
mkdir -p ~/.codex/skills
cp -R skills/skill-honer ~/.codex/skills/
```

For Claude Code:

```sh
mkdir -p ~/.claude/skills
cp -R skills/skill-honer ~/.claude/skills/
```

Start a new session if the skill doesn't show up right away.
