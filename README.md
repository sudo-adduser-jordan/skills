# skills

Agent skills in format `skills/<name>/SKILL.md`.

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

## Skills

| Skill | Description |
|---|---|
| `ask` | Route options, choices, and decisions through the ask feature |
| `comments` | No code comments; documentation lives in markdown |
| `logs` | JSONL logs under `./logs`, pretty and colorized |
| `tasks` | Taskfile.yml tasks with inline commands and colored logging |
| `tools` | Never sleep; wait through background work, automations, and subagents |
| `commits` | `tag: statement of change` commit messages with no description |

