# skills

Agent skills for OpenCode and any other agent that reads `skills/<name>/SKILL.md`.

## Install

```sh
npx skills add sudo-adduser-jordan/skills
```

Install each skill separately:

```sh
npx skills add sudo-adduser-jordan/skills --skill ask
npx skills add sudo-adduser-jordan/skills --skill comments
npx skills add sudo-adduser-jordan/skills --skill commits
npx skills add sudo-adduser-jordan/skills --skill logs
npx skills add sudo-adduser-jordan/skills --skill tasks
npx skills add sudo-adduser-jordan/skills --skill tools
```

Install one skill for a specific agent:

```sh
npx skills add sudo-adduser-jordan/skills --skill commits -a opencode
```

## Skills

| Skill | Description |
|---|---|
| `ask` | Route options, choices, and decisions through the ask feature |
| `comments` | No code comments; documentation lives in markdown |
| `logs` | JSONL logs under `./logs`, pretty and colorized |
| `tasks` | Taskfile.yml tasks with inline commands and colored logging |
| `tools` | Never sleep; wait through background work, automations, and subagents |
| `commits` | `tag: statement of change` commit messages with no description |

## Layout

```
skills/
  <name>/
    SKILL.md
```

Each `SKILL.md` carries `name` and `description` frontmatter plus an `## Instructions`
section. The same instructions are mirrored as sections in `AGENTS.md` so plain
instruction-following agents get them too; edit both when a rule changes.
