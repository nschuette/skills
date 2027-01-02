# Final review prompt

Give this prompt to the review subagent. Replace the placeholders.

````markdown
Review the full branch against its plan. Do not change files.

Plan: <path of the plan>
Concept: <path of the concept from the plan, or "None">
Test report: <path of the test report, or "None">
All phases are committed.
Get the base commit from the line `Commit:` in the plan.
Check it with `git merge-base --is-ancestor <base> HEAD`.
If the plan has no commit or the check fails, use `git merge-base HEAD origin/HEAD`. Reason: a rebase replaces the commits of the branch.
Run `git log --oneline <base>..HEAD` and `git diff <base>..HEAD`. Read each new file fully.

Check these points:

1. Goal: the branch reaches the goal of the plan.
2. Behavior: each row of the table "Behavior" is true in the code. Check the words that set the scope, for example "always" or "for all users".
3. Decisions: the code follows the section "Decisions".
   If there is a concept, the code follows its data model, interfaces and error cases. If the plan differs, the plan applies.
4. Out of scope: the branch changes nothing from the section "Out of scope".
5. Consistency: a name, a pattern or a rule is the same in all phases.
6. Leftovers: no phase leaves debug code, a temporary workaround, a TODO or code that a later phase made unused.
7. Test report: if there is a test report, it contains each manual check of the plan.
   Each passed check shows an action and a result that prove the requirement.

Check the branch as a whole, across the phases.
The user knows the deviations in the section "Progress". Report such a deviation only if it affects behavior, data or an interface.
Do not search for bugs. Another review does this. If you see a bug, report it as "Possible bug".
Report each finding in one line: `path:line`, the problem, and the point of the list.
If there are no findings, write "No findings".
````
