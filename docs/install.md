# Install

| Way | Agents | Systems |
| --- | --- | --- |
| [Plugin](#plugin) | Claude Code | macOS, Linux, Windows |
| [`scripts/install.sh`](#scriptsinstallsh) | Claude Code, Codex app | macOS, Linux |
| [Manual copy](#manual-copy) | Codex app | Windows |

In Claude Code, do not use the plugin and `scripts/install.sh` together, because then each skill shows two times.

## Plugin

In Claude Code, run these commands:

```
/plugin marketplace add nschuette/skills
/plugin install nschuette-skills@nschuette
```

Then add the [recommended settings](#recommended-settings).

The plugin adds a prefix to each skill. If a skill tells you to run `/implement`, run `/nschuette-skills:implement`.

To update the plugin, run these commands in a terminal:

```bash
claude plugin marketplace update nschuette
claude plugin update nschuette-skills@nschuette
```

To get automatic updates, run `/plugin`, open the marketplace `nschuette` and turn on auto-update.

`learn` needs a clone of this repository to change a principles skill, because Claude Code installs only a copy of the plugin.
It asks for the path of the clone. Then push the change and update the plugin.

## scripts/install.sh

```bash
git clone https://github.com/nschuette/skills.git
cd skills
./scripts/install.sh
```

The script copies the skills into `~/.claude/skills/` (Claude Code) and `~/.agents/skills/` (Codex app).
To use different folders, set `CLAUDE_SKILLS_DIR` and `AGENTS_SKILLS_DIR`.

If you use Claude Code, add the [recommended settings](#recommended-settings).

To update the skills, run `git pull` and `./scripts/install.sh` again. The script does not replace skills from other sources.

If you also have the plugin in claude.ai, run `claude plugin disable nschuette-skills@synced` in a terminal.
Reason: Claude Code also loads the plugins of your claude.ai account.

## Manual copy

1. Clone this repository, or download it as a ZIP file from GitHub.
2. Copy each folder in `skills/` into `%USERPROFILE%\.agents\skills\`.
3. To update the skills, copy the folders again.

## Recommended settings

For Claude Code, add this to `~/.claude/settings.json`:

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

- `allow`: the agent reads the files of a skill without a prompt. The `allowed-tools` of a skill are not sufficient, because they apply only in the first turn.
  The rules are for `scripts/install.sh`, the plugin and the plugin from claude.ai, in this order.
- `ask`: the agent asks before each push. Reason: the push makes the work visible to others.

## Cloud sessions of Claude Code

Cloud sessions do not load plugins from the `.claude/settings.json` of a repository, because they do not show the trust dialog.
To get the skills there, add these lines to the setup script of the cloud environment. I did not test this.

```bash
git clone --depth 1 https://github.com/nschuette/skills.git /tmp/nschuette-skills
/tmp/nschuette-skills/scripts/install.sh
```
