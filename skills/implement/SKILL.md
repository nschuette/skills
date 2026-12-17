---
name: implement
description: Implements a plan from create-plan phase by phase. Writes tests first, runs the checks and a review, commits and reports each phase. Reviews the full branch at the end. Use only when the user runs /implement.
disable-model-invocation: true
argument-hint: "[path of the plan]"
allowed-tools:
  - Bash(git branch --show-current)
  - Bash(git symbolic-ref *)
  - Bash(git rev-parse *)
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(git log *)
  - Read(~/.claude/skills/implement/**)
  - Read(~/.claude/plugins/cache/nschuette/**)
---

# Implement a plan

Plan: $ARGUMENTS

If the line before is empty or shows a placeholder, the plan is in the message that started this skill.
If no message names a plan, use the newest `*.plan.md` in `.agent-work/plans/<branch>/`. Replace each `/` in the branch with `-`.
If there is no plan, stop. Tell the user to run `/create-plan` first.

## Step 1: Prepare

1. Get the branch with `git branch --show-current`.
2. If the branch is `main`, `master` or the branch of `origin/HEAD`, stop. Reason: this skill commits, and commits belong on a feature branch.
3. Read the plan fully.
   If the line `Branch:` in the plan names another branch than the current branch, stop. Tell the user both branches.
   Reason: the plan describes the code of its branch.
   If the skill `coding-principles` is available, load it. Follow its rules in each phase.
   If the plan changes a UI and the skill `ui-principles` is available, load it too.
   If the plan changes documentation and the skill `doc-principles` is available, load it too.
4. Read the section "Progress". Start with the first phase that has open items. Reason: a new session continues where the last session stopped.
5. Run `git status --short`. If there are changes that are not from this plan, stop and ask the user.
6. If a phase has level 0, use level 1. Reason: level 0 no longer exists. Older plans can contain it.
7. If the user sets a level in the message, use it for the phases that the user names. Example: "all phases level 1".
8. Tell the user the start phase and the level of each open phase in one short message. Do not wait.

## Step 2: Implement the phase

1. If the phase has a test change, write the test first. Run it.
   If a test for new behavior passes before the change, stop and report it. Reason: the plan assumes behavior that already exists.
   A test that protects existing behavior can pass. Name it in the report.
2. Make the changes of the phase. Do only what the phase says.
3. If the code does not match the plan, stop and report the difference. Do not change the plan silently.
4. Run each automated success criterion of the phase. This skill calls them "checks".
5. If a check fails, fix the cause. If it still fails after two attempts, stop and report it.
6. Check off each done item in the plan.

## Step 3: Review the phase

Do this step at each level.

1. Start a review subagent with the prompt in `references/review.md`. Give it the path of the plan and the phase.
2. If no subagent tool is available, do the review yourself with the same prompt.
3. If a finding is clearly inside the plan, fix it. Then run the checks again.
4. Report each other finding to the user. Do not fix it.

## Step 4: Lower the level if necessary

Use level 1 for the current phase in these cases:

- A check still fails.
- The code does not match the plan.
- The review found a problem that you did not fix.
- The phase changed a file that the plan does not name.

Never raise a level. Only the user can raise it.

## Step 5: Commit and report

1. Update the section "Progress" in the plan. Use the format of `assets/progress.md`.
2. Write the phase report with `assets/phase-report.md`.
3. If the level is 1, show the report and stop. Wait for the approval of the user.
   After the approval, commit the phase. Then continue with the next phase.
4. If the level is 2 or 3, commit the phase. Show the report and continue with the next phase.
5. If the current level is 2 and the next phase has level 1, stop after the commit. Reason: the user must see the work before a risky phase.

Rules for commits:

- Stage only the files of the phase. Do not stage `.agent-work/`.
- Use the commit format of the project instructions.
- Do not push, amend, rebase or reset. Reason: the user can then review and revert each phase locally.

## Step 6: Review the branch

After the commit of the last phase:

1. Start a review subagent with the prompt in `references/final-review.md`. Give it the path of the plan.
2. If no subagent tool is available, do the review yourself with the same prompt.
3. Do not fix the findings. Reason: the phases are committed, and the user decides about each fix.

## Step 7: Finish

1. Set the section "Progress" to done.
2. Give a summary: one line for each phase with the commit hash, then all deviations and open points.
3. Show the findings of step 6. If there are no findings, write "No findings".
4. Tell the user to run a bug review of the branch, for example `/code-review` in Claude Code or `/review` in Codex.
   Reason: the review of step 6 compares the branch with the plan. It does not look for bugs.
5. Tell the user to review the commits and to push when the review is done.

## Guidelines

- Talk to the user in the language of the user. Write the plan updates in simple technical English.
- Keep the phase report short. The user reads it to decide where to look in the diff.
- If the user gives feedback on a phase, fix it in a new commit. Do not amend.
