# Skills

Personal skills for AI coding agents. It supports Claude Code and the Codex app.

This is my personal setup. You can use it, but I do not give support.

## Skills

| Skill | What it does | Start |
| --- | --- | --- |
| `create-plan` | Checks the task against the code and writes a phased implementation plan. Writes no code. | `/create-plan <task>` (Claude Code) or `$create-plan <task>` (Codex), only on request |
| `implement` | Implements a plan phase by phase, with tests first, checks, a review and a commit for each phase. Does the manual checks after the last phase and writes a test report. If the plan has more than one phase or a manual check led to a fix, reviews the full branch at the end. | `/implement <plan>` (Claude Code) or `$implement <plan>` (Codex), only on request |
| `explain` | Explains a feature or a workflow with Mermaid diagrams, a glossary and a reading path. Writes no code. | `/explain <topic>` (Claude Code) or `$explain <topic>` (Codex), only on request |
| `walkthrough` | Turns a branch, a commit range or a pull request into a review guide with a reading order and risks. Does not search for bugs. | `/walkthrough [diff]` (Claude Code) or `$walkthrough [diff]` (Codex), only on request |
| `learn` | Turns review feedback into a rule. Writes it to `coding-principles`, `ui-principles`, `doc-principles` or the project instructions, or proposes a lint rule or hook. | `/learn <feedback>` (Claude Code) or `$learn <feedback>` (Codex), only on request |
| `coding-principles` | Coding principles as if-then rules. Other skills read them when they plan, implement or review. | The agent loads it when it plans, writes or reviews code |
| `ui-principles` | UI principles as if-then rules for feedback, layout, states, accessibility and motion. A design system of the project has priority. | The agent loads it when it plans, builds or reviews a UI |
| `doc-principles` | Documentation principles as if-then rules for language (STE light), content and maintenance. Project conventions have priority. | The agent loads it when it writes or reviews documentation, comments or agent instructions |

## Install

Choose one way for each agent.
In Claude Code, do not use the plugin and `install.sh` together, because then each skill shows two times.
If you use `install.sh` and also have the plugin in claude.ai, run `claude plugin disable nschuette-skills@synced` in a terminal.
Reason: Claude Code also loads the plugins of your claude.ai account.

### Claude Code plugin (macOS, Linux, Windows)

Requirements: Claude Code.

In Claude Code, run these commands:

```
/plugin marketplace add nschuette/skills
/plugin install nschuette-skills@nschuette
```

In a terminal, run `claude plugin marketplace add nschuette/skills` and `claude plugin install nschuette-skills@nschuette`.

The plugin adds its name to each skill. Run `/nschuette-skills:create-plan` instead of `/create-plan`.

Claude Code does not update this plugin automatically.
To update it, run `claude plugin marketplace update nschuette` and `claude plugin update nschuette-skills@nschuette`.
To get automatic updates, run `/plugin`, open the marketplace `nschuette` and turn on auto-update.

Then add the [recommended settings](#recommended-settings).

### install.sh (macOS, Linux)

Requirements: git and at least one of Claude Code and the Codex app.

```bash
# Get the repository
git clone https://github.com/nschuette/skills.git

# Go to the repository folder
cd skills

# Copy the skills into ~/.claude/skills/ and ~/.agents/skills/
./install.sh
```

`install.sh` copies each folder in `skills/` into `~/.claude/skills/` and `~/.agents/skills/`.
After a change in the repository, run `./install.sh` again.
The script replaces only folders that it installed, and symlinks from older versions of the script.
To use different target folders, set `CLAUDE_SKILLS_DIR` and `AGENTS_SKILLS_DIR`.

Each agent reads these folders:

- Claude Code: `~/.claude/skills/`.
- Codex app: `~/.agents/skills/`.

Then add the [recommended settings](#recommended-settings).

### Manual copy (Codex app, Windows)

1. Get the repository with `git clone https://github.com/nschuette/skills.git`, or download it as a ZIP file from GitHub.
2. Copy each folder in `skills/` into `~/.agents/skills/`. On Windows, this folder is `%USERPROFILE%\.agents\skills\`.
3. After a change in the repository, copy the folders again.

## Usage

Example: a plan for a Jira ticket.

1. Create a branch for the task: `git switch -c feature/PROJ-123-csv-export`.
2. Run `/create-plan PROJ-123`. In Codex, run `$create-plan PROJ-123`.
   If a ticket tool such as a Jira MCP server is connected, the agent reads the ticket.
   If not, the agent asks you to paste the ticket text.
3. Answer the questions of the agent and choose an approach.
   If the ticket has gaps, the agent lists questions for the ticket author. On request, it writes a ticket comment.
4. Approve the outline. Check the level of each phase. See [Autonomy levels](#autonomy-levels).
   For a clear task with one phase, the agent does not wait for this approval.
   The agent writes the plan to `.agent-work/plans/<branch>/`. See [Work files](#work-files).
5. Review the plan. Give feedback in the same session. The agent changes the plan file.
6. Start a fresh context and run `/implement <path of the plan>`. The agent shows the lines to copy.
   In Claude Code, run `/clear` first. In Codex, run `/new`, then `$implement <path of the plan>`.
   The agent implements one phase at a time and writes a report for each phase.
   After the last phase, it does the manual checks of the plan, for example a request to an endpoint or steps in a browser.
   It shows the results in a test report. You do only the checks that the agent cannot do.
   The level of the phase decides if the agent stops for your approval.

The task can also be a text or a file:

```
/create-plan add a CSV export to the report page
/create-plan notes/csv-export.md
```

You can also describe the task in the conversation first. Then run `/create-plan` without a task.

Other skills for the same workflow:

- Before a task in unknown code, run `/explain <topic>`. `create-plan` reads the explanation later.
- After `implement`, or for a pull request of a colleague, run `/walkthrough`. It shows where to start and where to look closely.

## Autonomy levels

`create-plan` gives each phase a level. `implement` reads the level.

| Level | What `implement` does |
| --- | --- |
| 1 | Stops after the phase. Commits after your approval. This is the default. |
| 2 | Commits the phase and continues. Stops before a phase with level 1. |
| 3 | Implements and commits all phases. Stops only after a phase with level 1. You review at the end. |

At each level, `implement` runs the checks and a review against the plan.
After the last phase, it does the manual checks. If a check fails, it fixes the cause in a new commit.
If the fix changes code of a phase with level 1, it asks for your approval before the commit.
Migrations, authentication, public APIs and payments always get level 1.
`implement` can lower a level, for example when a check fails. Only you can raise a level.
To set a maximum for a project, write it into the `CLAUDE.md` or `AGENTS.md` of the project, for example "Maximum autonomy level: 1".
To change the levels for one run, say it at the start, for example `/implement <plan>, all phases level 1`.

If the plan has more than one phase or a manual check led to a fix, a subagent reviews the full branch against the goal, the behavior and the decisions of the plan at the end.
This review does not search for bugs. For bugs, run `/code-review` in Claude Code or `/review` in Codex.

`implement` commits only on a feature branch. It never pushes, amends, rebases or resets.

## Work files

`create-plan` writes plans into the project. `implement` writes the test report next to the plan.
`explain` writes explanations. `walkthrough` writes a review guide only on request:

```
<project root>/.agent-work/plans/<branch>/YYYY-MM-DD-<slug>.plan.md
<project root>/.agent-work/plans/<branch>/YYYY-MM-DD-<slug>.test-report.md
<project root>/.agent-work/explain/<slug>.explain.md
<project root>/.agent-work/walkthrough/<slug>.walkthrough.md
```

You can open the files in your editor next to the code.
The skills never commit these files. Each skill creates `.agent-work/.gitignore` with the line `*`, so git ignores the folder.
Nothing changes in the repository. You need no global gitignore.

Do not run `git clean -fdx`, because it deletes ignored files and so your plans. Use `git clean -fdx -e .agent-work` instead.

## Recommended settings

### Claude Code

Add this to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Read(~/.claude/skills/**)",
      "Read(~/.claude/plugins/cache/nschuette/**)",
      "Read(~/.claude/plugins/synced/*/nschuette-skills/**)"
    ],
    "ask": ["Bash(git push *)"]
  }
}
```

- `allow`: the agent can read the files of a skill without a prompt. The `allowed-tools` of a skill are not sufficient, because they apply only in the first turn.
  The first rule is for `install.sh`. The second rule is for the plugin. The third rule is for the plugin from claude.ai.
- `ask`: the agent asks before each push. Reason: `implement` commits by itself from level 2. The push is the step that makes the work visible to others.

## Known limitations

- Only Claude Code replaces `$ARGUMENTS`. Codex takes the task from the message.
- Cloud sessions of Claude Code do not load plugins from the `.claude/settings.json` of a repository.
  Reason: the plugins need the trust dialog, and a cloud session does not show it.
  To get the skills in a cloud session, add these lines to the setup script of the cloud environment. I did not test this.

  ```bash
  git clone --depth 1 https://github.com/nschuette/skills.git /tmp/nschuette-skills
  /tmp/nschuette-skills/install.sh
  ```

- With the plugin, `learn` asks for the path of a clone of this repository. Reason: Claude Code installs a copy of the plugin.
  `learn` writes a rule for `coding-principles`, `ui-principles` or `doc-principles` only into the clone. Then push the change and update the plugin.
- The skills tell you to run `/create-plan`, `/implement` or `/walkthrough`. With the plugin, add the prefix `nschuette-skills:`.
- `install.sh` copies the skills and does not link them. Reason: Claude Code checks a `Read` rule against the real path of a file. A rule for `~/.claude/skills/` does not match a file in a symlinked folder. See [anthropics/claude-code#106433](https://github.com/anthropics/claude-code/issues/106433).

## Conventions

Writing rules, skill conventions and the commit format are in [CLAUDE.md](CLAUDE.md).

## Credits

`create-plan` uses ideas from the research, plan and implement workflow of [HumanLayer](https://github.com/humanlayer/humanlayer).

## License

[MIT](LICENSE)
