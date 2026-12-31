# Manual checks

A manual check is an action without an automated test, for example a request, a command or steps on a page.
The section "Manual checks" of the plan lists them. If you can do a check, do it yourself.
If the plan has no manual checks, do not write a test report.

## Do the checks

1. Use only a local environment or a test environment. Reason: a check can change data or send messages.
   If the application does not run, start it.
2. For a check on a page, use a browser tool of the session, for example the built-in browser of the desktop app.
   If the session has no browser tool, check the behavior without a browser if that proves the same result, for example with a request.
3. If a check needs a login, use a test user of the project. Do not use the credentials of the user.
4. Compare the result with the expected result of the plan.
5. Write the result into the test report immediately after the check. Reason: a new session does not have the output.
6. If you cannot do a check, write "not tested" and the reason. Do not guess a result.
   Do the same for each check that the plan marks with "user".
7. After the checks, stop each process that you started and remove your test data.

## If a check fails

If the check belongs to a phase that is not committed, follow step 2 of the skill. Otherwise follow these rules:

- Fix the cause. If the check still fails after two attempts, stop and report it.
- If the project has automated tests, add a test that finds the problem.
- After the fix, run the automated checks of all phases again. Repeat each manual check that uses the changed code.
  If you are not sure, repeat the check. If you cannot repeat it, write into the test report that the code changed after the check.
- If the fix changes behavior that the plan does not describe, do not make the fix. Stop and report the failed check.
- Put the fix into its own commit. The rules for commits in step 5 of the skill apply.
- If the fix changes code of a phase with level 1, show the diff and the failed check before the commit. Commit after the approval of the user.
  Reason: the user approved that code before the fix.
- Name each fix as a deviation in the section "Progress".
- If you stop, set the line "Manual checks" in the section "Progress" to "stopped" or "waiting for approval".

## Write the test report

Save the report next to the plan. Replace `.plan.md` in the file name with `.test-report.md`.
Use the structure of `assets/test-report.md`.

- Copy each action and each result from the real output. If you do not have the output, repeat the check.
  Reason: the user must be able to trust and repeat each check.
- Shorten a request or a response to the fields that prove the result. Mark each cut with `...`.
- Replace tokens, passwords and personal data with `<removed>`.
- Do not list automated tests. Name the requirements that have only automated tests in one line.
- If the user reports the result of a check, add it with the source "user".
