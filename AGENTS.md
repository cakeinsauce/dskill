# dskill: rules for agents

Personal collection of agent skills. Each skill lives in exactly one category:

```
<category>/<skill-name>/SKILL.md
```

## Categories

| Folder | What goes there |
|---|---|
| `research` | Markets, labor market, startup ideas, competitors and analogues |
| `devops` | Kubernetes, Helm, Airflow, GitLab CI, live tests |
| `workflow` | Merge request reviews, daily digests, Mattermost |
| `agents` | OpenCode and OpenWork setup, MCP, automations |
| `web` | Websites, design, animation |
| `finance` | Trading, personal finances |
| `personal` | Genealogy and other personal topics |

Pick the category by the skill's main purpose. Ask the user before adding a new category.

## Naming

An agent chooses a skill by its name and description alone, before reading the body, so both must be explicit.

- The folder name and `name` in the frontmatter are identical.
- Lowercase Latin letters, digits and single hyphens only, 64 characters at most.
- Name the subject and the action or result: `labor-market-research`, `helm-chart-live-testing`.
- Do not use vague names: `research`, `helper`, `utils`, `my-skill`, `workflow-2`.
- The name is unique across all categories and among the skills in `~/.config/opencode/skills/`.
- The main file is always named `SKILL.md`.
- Supporting files have explicit names too: `report-template.md`, `salary-sources.md`, not `template.md`, `notes.md`.

## Description

- Start with "Use when" and list the concrete situations that should trigger the skill.
- Include the words the user actually says, in Russian and in English.
- Say when not to use the skill if it is easy to confuse with another one.
- Keep it under 1024 characters.

```markdown
---
name: labor-market-research
description: "Use when researching the labor market: salaries, demand for a profession, vacancies, employer requirements, comparing regions. Triggers: исследуй рынок труда, сколько платят, востребованность профессии, анализ вакансий."
---
```

## Content

- Save the method, not the results: steps, criteria, sources, report template, mistakes to avoid. Figures go stale.
- This repository is public. No passwords, tokens, keys, internal addresses, employer's internal details, personal financial data or other people's personal data. If a skill needs them, ask the user whether to generalize it or keep it local only.

## Saving or updating a skill

1. Run `git pull --ff-only`.
2. Create or edit `<category>/<skill-name>/SKILL.md`.
3. Check the naming, the description and the absence of secrets.
4. Update the skill table in `README.md`.
5. Make sure `~/.config/opencode/skills/<skill-name>` is a symlink to the skill folder in this repository. Never keep a second copy and never overwrite an unrelated skill with the same name.
6. Commit only the files of this change and push to `main`. No merge request is needed here.

Commits use the local git identity of this repository, and the remote belongs to the GitHub account `cakeinsauce`.
