---
name: walkthrough
description: Turns a diff into a review guide with a reading order, the intent of each file, deviations from the plan and risks. Works for a commit range, a branch or a pull request. Does not search for bugs. Use only when the user runs /walkthrough.
disable-model-invocation: true
argument-hint: "[commit, range, branch or pull request]"
allowed-tools:
  - Bash(git branch --show-current)
  - Bash(git rev-parse *)
  - Bash(git symbolic-ref *)
  - Bash(git merge-base *)
  - Bash(git diff *)
  - Bash(git log *)
  - Bash(git show *)
  - Read(~/.claude/skills/walkthrough/**)
  - Read(~/.claude/plugins/cache/nschuette/**)
  - Read(~/.claude/plugins/synced/*/nschuette-skills/**)
---

# Write a review guide

Diff: $ARGUMENTS

If the line before is empty or shows a placeholder, the diff is in the message that started this skill.
If no message names a diff, use the current branch.
Do not change project code. Do not commit.

## Step 1: Get the diff

1. If the user names a pull request, get its description, its commits and its diff with a tool, for example `gh pr view` and `gh pr diff`.
2. If the user names a commit or a range, use it.
3. If the user names no diff and the branch is `main`, `master` or the branch of `origin/HEAD`, ask for the diff. Stop.
4. Otherwise use the current branch. Find the base in this order:
   - The line `Commit:` of the plan in `.agent-work/plans/<branch>/`. Replace each `/` in the branch with `-`.
     Use it only if `git merge-base --is-ancestor <commit> HEAD` succeeds. Reason: a rebase replaces the commits of the branch.
   - `git merge-base HEAD origin/HEAD`.
   - If `origin/HEAD` does not exist, `git merge-base HEAD main`, or `master` if `main` does not exist.
5. Run `git log --oneline <base>..HEAD` and `git diff --stat <base>..HEAD`.

## Step 2: Read the context

1. If there is a plan for the branch, read the sections "Goal", "Behavior", "Decisions", "Out of scope" and "Progress".
2. If there is a test report next to the plan, read it. Do not repeat its checks. Refer to it instead.
3. If there is no plan, take the goal from the pull request, the commit messages or the ticket.
   If no source states the goal, write "Goal unknown" and continue.

## Step 3: Size the review

If the diff has more than about 400 changed lines without generated files, split the review into parts.
If each commit is complete on its own, use the commits as parts. Otherwise split by component.
Reason: a reviewer finds fewer problems in a large diff.

## Step 4: Analyze the diff

1. Read each changed file. If the diff alone does not show the intent, read the full file.
2. Sort the files with `references/reading-order.md`.
3. Write the intent of each file in one line.
4. Find the risks with `references/reading-order.md`. Give each risk a `path:line`.
5. If there is a plan, compare the diff with it. List each deviation and each change outside the plan.
   The plan lists known deviations in "Progress". Name them, but do not repeat their reason.
6. If a flow changes across more than two components, add a Mermaid diagram of the new flow.

Do not search for bugs. If you see a bug, list it as "Possible bug" under the risks.
Reason: the user runs a bug review separately, for example `/code-review`.

## Step 5: Show the guide

1. Write the guide with the structure of `assets/walkthrough-template.md`.
2. Write in the language of the user.
3. Show the guide in the chat.
4. If the user asks for a file, write it to `.agent-work/walkthrough/<slug>.walkthrough.md`.
   If `<project root>/.agent-work/.gitignore` does not exist, create it with the single line `*`.

## Guidelines

- Keep each line short. The user reads the guide next to the diff.
- Do not describe what the diff shows. Describe the intent and where to look.
- If the diff is from another author, list the questions for the author at the end.
