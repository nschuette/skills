---
name: coding-principles
description: Coding principles as if-then rules for scope, commits, abstraction, errors, tests and comments. Load this skill before you plan, write, change or review code in any project, also for small changes.
---

# Coding principles

These rules describe how the user wants to plan, write and review code.
They apply in each project, private and at work.
Project conventions are not in this file. They are in the `CLAUDE.md` or `AGENTS.md` of the project.

## How to use

1. If a project instruction conflicts with a rule, follow the project instruction. Reason: the team agreed on it.
2. If the task conflicts with a rule, follow "Push back first" in the section "Scope".
3. If you review a change, report each violation with the name of the rule.
4. Do not report a violation that lint, the formatter or the type check finds.

## Scope

- **Task sets the scope.** If the task does not ask for a change, do not make it.
  Example: in a bugfix, do not refactor the function next to it.
- **No guessed defaults.** If a requirement is unclear and the readings lead to different behavior, data or interfaces, ask.
  Otherwise choose one reading and name it in the result.
- **Push back first.** If the task conflicts with the code, the plan or a rule here, tell the user before you change code.
  Give the reason and an alternative. Wait for the decision. Then follow it.
  Examples: the task says "store the date as a string", the existing code uses `DateTimeImmutable`.
  The task says "all users", the existing code checks an admin flag.
- **Push back only on real conflicts.** If the task explicitly asks to change existing code, it does not conflict with that code.
  Example: "change the dates from `DateTimeImmutable` to strings".
  If the user already decided the conflict, do not ask again. Example: the decision is in the plan.
  If the conflict does not affect behavior, data or an interface, do not wait. Follow the task. Name the conflict in the result.

## Changes

- **Small commits.** Keep each commit small enough to review in one pass.
  If a commit changes more than about 400 lines, split it.
- **Refactor apart from behavior.** If a change refactors code and changes behavior, put each part into its own commit.
  Reason: the reviewer then sees the behavior change alone.
- **Move without change.** If you move code, do not change it in the same commit.

## Design

- **Extract at the second use.** If logic has one caller, keep it at the caller.
  Extract it when a second caller needs it.

## Errors

- **No silent catch.** Never catch an error and ignore it. Do not hide an error behind a fallback value.
  Reason: the error then appears later at a different place.
- **Catch only to handle.** If you can handle an error at a place, catch it there.
  Example: retry the call, or wrap the error in a domain error with context.
  If you cannot handle it, let it propagate to the entry point.
- **Cheap checks first.** Validate the input before expensive work and before side effects.
  Expect that the action can still fail. Reason: the state can change after the check.

## Error messages

- **Reader first.** Before you write an error message, decide who reads it.
  Examples: the end user, the developer who calls the code, your own team.
  Use words that this reader knows.
- **Cause and next step.** Tell what failed, which value caused it and what the reader can do.
  If the value is secret, for example a password or a token, do not name it.
  If the reader can do nothing, say so. Do not invent a step.
  Example: "`from` (2026-03-04) is after `to` (2026-03-01). Set `to` to a later date.", not "Invalid request".
- **Translate at the entry point.** Turn an internal error into a message for the reader at the entry point.
  Keep the original error as the cause.
  Reason: only the entry point knows what the reader wanted and what the reader may see.
- **Reveal only what the reader may know.** Do not show stack traces, SQL, host names or secrets to an external reader.
  Do not reveal data about other users.
  If the existence of a resource is confidential, answer the same way as for a resource that does not exist.
- **Details in the log.** If you hide details from the reader, log them. Do not log secrets.
  If the project has request IDs, log the details with the ID and return the same ID to the reader.
- **One error format.** If the project has an error format, use it.
  If the project has error codes, give each new error a stable code.
  Reason: clients must not parse the message text.

## Tests

- **Test behavior.** Check what the code does, not how it does it.
  Example: check the response of an endpoint, not that a private method was called.
- **Mock only external systems.** Mock network services, the clock and other systems that you do not control.

## Comments

- **Comments give the reason.** Write a comment only to explain why. The code shows what it does.
- **Docblocks and longer comments.** If you write a docblock or a comment with more than one sentence, load the skill `doc-principles`.
