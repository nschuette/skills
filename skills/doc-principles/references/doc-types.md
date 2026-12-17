# Documentation types

Rules for each documentation type. The rules in `SKILL.md` apply too.
If the project has a template for a type, use the template.

## Code comments

- Write a comment only to explain why. The code shows what it does.
- If a comment describes a step of the code, rename the code or extract a function instead.
- Do not leave commented-out code. Reason: git keeps the old version.

## Docblocks

- Write a docblock only for a public API.
- If the types tell enough, do not write a docblock.
  Examples of what types do not tell: units, exceptions, side effects, thread safety, the meaning of `null`.
- If the signature has a type, do not repeat the type in the docblock.
- If the language has a convention for docblocks, follow it.
  Example: in Go, start the comment with the name of the function.

## README

A README answers these questions, in this order:

1. What is this, and for whom?
2. How do I install it and run it the first time?
3. How do I run the tests?
4. Where do I find more information?

- Keep the README short. Link to deeper documentation.
- Do not write an API reference into the README. Reason: the code or a generated reference shows the API.

## ADR

An ADR (architecture decision record) has these sections:

1. Context: the problem and the constraints.
2. Decision: what the team decided.
3. Options: the rejected options and why the team rejected them.
4. Consequences: what becomes easier and what becomes harder.

- Do not change an accepted ADR. If a decision changes, write a new ADR. Link both ADRs.
  Reason: an ADR records why the team decided at that time.

## Changelog

- Describe the effect for users. Do not copy the list of commits.
- Group the entries by type, for example "Added", "Changed", "Fixed" and "Removed".
- If the project has no changelog format, use [Keep a Changelog](https://keepachangelog.com/).

## Agent instructions

Agent instructions are `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, rules files and prompts.

- Write only what the agent cannot find in the code or in its default behavior.
- Give a reason for each rule that is not obvious. Reason: the agent then handles edge cases.
- Keep the main file short. Put details into separate files. Refer to each file in the step that needs it.
  Reason: the agent reads a file only when it reaches the step.
- Do not repeat a rule from another instruction file. Refer to it.
