# Skills

Personal skills for AI coding agents. It supports Claude Code and the Codex app.

## Layout

- `skills/<name>/`: one folder for each skill. The folder name is the skill name. The structure follows the [Agent Skills specification](https://agentskills.io/specification):
  - `SKILL.md`: required. Frontmatter and instructions.
  - `assets/`: templates and other static files.
  - `references/`: documentation that the agent reads only when necessary.
  - `scripts/`: code that the agent runs.
  - `agents/openai.yaml`: Codex settings, for example the invocation policy.
- `.claude-plugin/`: the marketplace `nschuette` with the Claude Code plugin `nschuette-skills`. The plugin reads all skills from `skills/`.
- `scripts/install.sh`: copies each skill folder into `~/.claude/skills/` and `~/.agents/skills/`. Run it again after each change.
- `README.md`: overview, plugin install and the list of skills. Update the list when you add or remove a skill.
- `docs/install.md`: all install ways, updates, recommended settings and cloud sessions.

## Writing rules

Write all files in this repository in English.
Before you write or review text in this repository, read `skills/doc-principles/SKILL.md`.
Follow its rules. These additions apply only to this repository:

- Keep each `SKILL.md` short, with 200 lines or fewer. Put only the steps into `SKILL.md`.
  Put details into `references/` and templates into `assets/`. Refer to each file in the step that needs it.
  Reason: the agent reads a file only when it reaches the step.

## Skill conventions

- Frontmatter: `name` is the folder name. `description` tells the agent what the skill does and when to use it.
- Of the supported agents, only Claude Code uses `disable-model-invocation` and `argument-hint`. Neither field is part of the Agent Skills specification.
- In `SKILL.md`, refer to other files with a path relative to the skill folder, for example `references/api.md`.
- If a skill starts a workflow or writes files, set `disable-model-invocation: true` and add `agents/openai.yaml` with `allow_implicit_invocation: false`. Then the skill runs only when the user starts it.
- Write `$ARGUMENTS` only once, and only in a line that also makes sense without substitution. Reason: only Claude Code replaces it.
- A skill must work without this repository. It cannot rely on this `CLAUDE.md`, because `scripts/install.sh` copies only the skill folder.
- Do not put project-specific details in a skill: test commands, commit format, ticket keys. These come from the project's `CLAUDE.md` or `AGENTS.md`.
- Do not put company-internal details in this repository. The repository can become public.

## Agent work files

Skills write work files (concepts, plans, test reports, explanations, review guides) into the project, in the folder `.agent-work/`:

```
<project root>/.agent-work/
  plans/<branch>/YYYY-MM-DD-<slug>.plan.md
  plans/<branch>/YYYY-MM-DD-<slug>.test-report.md
  concepts/YYYY-MM-DD-<slug>.concept.md
  explain/<slug>.explain.md
  walkthrough/<slug>.walkthrough.md
```

- `<branch>`: current branch. Replace each `/` with `-`.
- A skill never commits work files. Before a skill writes, it creates `.agent-work/.gitignore` with the single line `*`.
  Reason: git then ignores the folder without a change in the repository. Claude Code does not let a skill write into `.git/`.
- Do not use `.agents/`. Reason: Codex reads project skills from `.agents/skills/`.

## Commits

Use Conventional Commits in English.

- Format: `<type>(<scope>): <summary>`
- Types: `feat`, `fix`, `docs`, `refactor`, `chore`.
- Scope: the skill name (`create-plan`) or the changed part (`install`, `readme`). For changes across the repository, omit the scope.
- Summary: 50 characters or fewer, lowercase, imperative, no period at the end.
- Body: optional. Use bullet points that tell what changed and why.
- Do not add attribution lines such as `Co-Authored-By`.
- Before each commit, read the added lines with `git diff --cached`.
- Check each added line against the writing rules. If a line breaks a rule, correct it first.
  Reason: reviews found the passive voice, a condition after the instruction and synonyms in new text.

## Releases

Each release has a tag `vX.Y.Z` and a GitHub release.

1. Before the tag, set `version` in `.claude-plugin/plugin.json` to `X.Y.Z`.
2. Commit this change.
3. Create the tag on this commit.

Reason: Claude Code offers a plugin update only if `version` changes.

## Test a skill

1. Run `./scripts/install.sh`.
2. Start a new session of each supported agent in a test project.
3. Run the skill and check the result.
