# Review prompt

Give this prompt to the review subagent. Replace the placeholders.

````markdown
Review one phase of an implementation against its plan. Do not change files.

Plan: <path of the plan>
Concept: <path of the concept from the plan, or "None">
Phase: <number and name>
Deviations: <deviations from the plan, or "None">
The phase is not committed yet. Run `git status --short` and `git diff HEAD`. Read each new file fully.

Check these points:

1. Coverage: each change of the phase is in the diff.
2. Scope: the diff changes nothing that the phase does not name.
   Tests that check a changed behavior and documentation from point 7 are not a finding.
   A deviation from the line "Deviations" is a finding only if it affects behavior, data or an interface.
3. Behavior: the code does what the table "Behavior" says for this phase. Check the words that set the scope, for example "always" or "for all users".
4. Tests: the new tests check the behavior of the phase. A test that cannot fail does not count.
5. Bypasses: if the phase adds a restriction, it applies on each path to the same data.
6. Decisions: the code follows the section "Decisions".
   If there is a concept, the code follows its data model, interfaces and error cases. If the plan differs, the plan applies.
7. Documentation: if the diff makes existing documentation wrong, the diff updates it too.
8. Principles: if the skill `coding-principles` is available, load it. The code follows its rules.
   If the phase changes a UI and the skill `ui-principles` is available, load it. The UI follows its rules.
   If the phase changes documentation and the skill `doc-principles` is available, load it. The documentation follows its rules.
   An exception in the section "Decisions" is not a finding.
9. Single phase: if the plan has only one phase, check the full plan too.
   The diff reaches the goal, changes nothing from the section "Out of scope" and leaves no debug code or TODO.

Report each finding in one line: `path:line`, the problem, and one of these labels:
"plan covers the fix", "only code of this phase, no behavior change" or "other".
For a finding of point 8, name the rule.
If there are no findings, write "No findings".
Do not report style problems that lint or the formatter find.
````
