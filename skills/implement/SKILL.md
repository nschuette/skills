---
name: implement
description: Implements a plan from create-plan phase by phase. Writes tests first, runs the checks and a review, commits and reports each phase. At the end, does the manual checks, writes a test report and reviews the full branch. Use only when the user runs /implement.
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
  - Read(~/.claude/plugins/synced/*/nschuette-skills/**)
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
   If the line `Concept:` in the plan names a file, read it fully. It defines the data model, the interfaces and the error cases.
   If the plan and the concept differ, follow the plan. Reason: the plan is newer.
   If the file does not exist, stop and tell the user.
   If the skill `coding-principles` is available, load it. Follow its rules in each phase.
   If the plan changes a UI and the skill `ui-principles` is available, load it too.
   If the plan changes documentation and the skill `doc-principles` is available, load it too.
4. Read the section "Progress". The start phase is the first phase that is not done.
   Reason: a new session continues where the last session stopped.
5. Run `git status --short`. If there are changes that are not from this plan, stop and ask the user.
6. If the user sets a level in the message, use it for the phases that the user names. Example: "all phases level 1".
7. Tell the user the start phase and the level of each open phase in one short message. Do not wait.
8. If the start phase waits for approval, continue with step 5 for this phase. Write its report from the plan and the diff.
9. If all phases are done, continue with step 6. Skip each manual check that passed in the test report.
   If a fix waits for approval, show its diff and the failed check again.

## Step 2: Implement the phase

1. If the phase has a test change, write the test first. Run it.
   If a test for new behavior passes before the change, stop and report it. Reason: the plan assumes behavior that already exists.
   A test that protects existing behavior can pass. Name it in the report.
   If an earlier session already changed code of this phase, the test can pass too. Continue in this case.
2. Make the changes of the phase. Do only what the phase says.
   If a change makes documentation wrong, update the documentation in the same phase.
   If the plan changes a behavior, update the tests that check the old behavior.
   Do both also if the plan does not name the file.
3. If the code does not match the plan and the difference affects behavior, data or an interface, stop and report it.
   Otherwise adapt the change and continue. Name the deviation in the phase report.
4. Run each success criterion of the phase.
5. If the plan assigns a manual check to this phase, do it now. Follow `references/manual-checks.md`.
   Do all other manual checks in step 6.
6. If a success criterion or a manual check fails, fix the cause. If it still fails after two attempts, stop and report it.
7. Check off each done item in the plan.
8. If you stop in this step, set the phase to "stopped" in the section "Progress". Write the reason into the open points.
   Reason: a new session then knows that the phase is not complete.

## Step 3: Review the phase

Do this step at each level.

1. Start a review subagent with the prompt in `references/review.md`. Give it the path of the plan, the phase and the deviations from the plan.
2. If no subagent tool is available, do the review yourself with the same prompt.
3. Fix a finding in these cases. Then run the success criteria again.
   - The plan covers the fix.
   - The finding concerns only code of this phase, and the fix does not change behavior.
4. Report each other finding to the user. Do not fix it.

## Step 4: Lower the level if necessary

Use level 1 for the current phase in these cases:

- You stopped in this phase because of a failed check or a difference from the plan.
- The review found a problem that you did not fix.
- The phase changed a file that the plan does not name. Documentation, tests and adapted changes from step 2 do not count.

Never raise a level. Only the user can raise it.

## Step 5: Commit and report

1. Write the phase report with `assets/phase-report.md`.
   Add the deviations and the open points to the section "Progress". Use the format of `assets/progress.md`.
2. If the level is 1, set the phase to "waiting for approval" in the section "Progress".
   Show the report and stop. After the approval of the user, commit the phase.
3. If the level is 2 or 3, commit the phase and show the report.
4. After the commit, set the phase to "done" in the section "Progress". Add the commit hash.
5. If the current level is 2 and the next phase has level 1, stop. Reason: the user must see the work before a risky phase.
   Otherwise continue with the next phase. After the last phase, continue with step 6.

Rules for commits:

- Put the phase into one commit. If a rule of `coding-principles` requires smaller commits, split the phase.
- Stage only the files of the phase. Do not stage `.agent-work/`.
- Use the commit format of the project instructions.
- Do not push, amend, rebase or reset. Reason: the user can then review and revert each phase locally.

## Step 6: Do the manual checks

Do this step after the commit of the last phase. Reason: the manual checks test the finished state.

1. Do the manual checks of the plan. Follow `references/manual-checks.md`.
2. If a check fails, fix the cause in a new commit. The reference tells when to stop for the user.
3. Write the test report.

## Step 7: Review the branch

If the plan has only one phase and step 6 made no commit, skip this step. Reason: the review of step 3 checked the same diff.
Otherwise do this after step 6:

1. Start a review subagent with the prompt in `references/final-review.md`. Give it the path of the plan and the path of the test report.
2. If no subagent tool is available, do the review yourself with the same prompt.
3. Do not fix the findings. Reason: the phases are committed, and the user decides about each fix.

## Step 8: Finish

1. Set the section "Progress" to done.
2. Give a summary: one line for each phase with the commit hash, then all deviations and open points.
3. Show the test report in full and give its path. If there is no test report, write "Only automated tests".
4. If you did step 7, show its findings. If there are no findings, write "No findings".
5. Tell the user to run a bug review of the branch, for example `/code-review` in Claude Code or `/review` in Codex.
   Reason: the reviews of this skill compare the code with the plan. They do not search for bugs.
6. Tell the user to review the commits and to push when the review is done.
   If the branch has more than one phase, tell the user that `/walkthrough` writes a reading order for the full branch.

## Guidelines

- Talk to the user in the language of the user. Write the plan updates in simple technical English.
- Keep the phase report short. The user reads it to decide where to look in the diff.
- If the user gives feedback on a phase without a commit, change the working tree. Run the success criteria again and show the report again.
- If the user gives feedback on a committed phase, fix it in a new commit. Do not amend.
- If you change code after the manual checks, repeat the manual checks that use this code. Update the test report.
