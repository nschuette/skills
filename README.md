# Skills

Personal skills for AI coding agents: plan a task, implement it in phases, review the result.
They work in Claude Code and the Codex app.

This is my personal setup. You can use it, but I do not give support.

## Workflow

```
/create-plan PROJ-123      # checks the ticket against the code, asks questions, writes a plan
/implement <plan>          # implements the plan in phases, with tests and a review for each phase
/walkthrough               # shows you where to start the review and where to look closely
```

You approve the plan before `implement` starts. By default, `implement` stops after each phase, and you review the diff before the commit.
To let it continue without a stop, raise the autonomy level of a phase in the plan.
It commits only on a feature branch and never pushes.

The task can be a ticket, a text or a file.

## Skills

You start these skills:

| Skill | What it does |
| --- | --- |
| [`explain`](skills/explain/SKILL.md) | Explains a feature or a workflow with diagrams and a reading path. |
| [`create-plan`](skills/create-plan/SKILL.md) | Writes an implementation plan with phases. |
| [`implement`](skills/implement/SKILL.md) | Implements a plan phase by phase. |
| [`walkthrough`](skills/walkthrough/SKILL.md) | Turns a diff or a pull request into a review guide. |
| [`learn`](skills/learn/SKILL.md) | Turns review feedback into a permanent rule. |

The agent loads these skills when it needs them:

| Skill | Rules for |
| --- | --- |
| [`coding-principles`](skills/coding-principles/SKILL.md) | Code, tests and commits |
| [`ui-principles`](skills/ui-principles/SKILL.md) | User interfaces |
| [`doc-principles`](skills/doc-principles/SKILL.md) | Documentation, comments and agent instructions |

## Install

In Claude Code, run these commands:

```
/plugin marketplace add nschuette/skills
/plugin install nschuette-skills@nschuette
```

The plugin adds a prefix to each skill, for example `/nschuette-skills:create-plan`.

For the Codex app, an installation without the prefix, updates and recommended settings, see [docs/install.md](docs/install.md).

## Work files

The skills write plans, reports and explanations into `.agent-work/` in your project. Git ignores this folder.

Do not run `git clean -fdx`, because it deletes your plans. Use `git clean -fdx -e .agent-work` instead.

## Credits

`create-plan` uses ideas from the research, plan and implement workflow of [HumanLayer](https://github.com/humanlayer/humanlayer).

## License

[MIT](LICENSE)
