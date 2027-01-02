# <Title>

Project: <project> · Branch: <branch> · Commit: <short hash> · Date: <YYYY-MM-DD>
Ticket: <ticket key or link, or "none">
Concept: <path of the concept, or "none">

## Goal

1 to 3 sentences: what is different when the work is done.

## Behavior

| ID | Requirement | Now | After | Phase | Checked by |
|---|---|---|---|---|---|
| R1 | <words of the task> | <behavior now> | <behavior after> | 1 | <test, manual, or test and manual> |

## Approach

The chosen approach and the reason in 1 to 3 sentences.
Rejected options: one line for each option, with the reason.

## Decisions

- <Decision about behavior that the task does not state>. Reason: <reason>.
- <Exception to a requirement>. Source: <quote from the task or statement of the user>.
- <Contradiction between the task and the code>. Applies: <statement that applies>.

If there are no entries, write "None".

## Out of scope

- <What this plan does not change>

## Phase 1: <Name>

Level: <1 to 3> · Reason: <one line>

### Changes

- Add test `<test name>` to `path/to/test`: <behavior that the test checks>.
- Add `<signature>` to `path/to/file`.
- Change `path/to/file`: <what changes>.

### Review focus

- <What only a human can judge in this phase, for example a name, a boundary or a risk>

### Success criteria

- [ ] `<exact command>`

If the phase has no automated check, write "None".

## Phase 2: <Name>

...

## Manual checks

- R1: <exact action, for example a request to an endpoint or steps on a page>. Expected: <result>.
- R2, in phase 1: <exact action>. Expected: <result>. Reason: <why the check cannot wait until the end>.
- R3, user: <exact action>. Expected: <result>. Reason: <why the agent cannot do it>.

If there are no manual checks, write "None".

## Current state

Only the facts that the implementation needs. One line for each fact, with a `path:line` reference.

## Progress

Not started. The skill `implement` updates this section after each phase.
