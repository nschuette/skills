---
name: doc-principles
description: Documentation principles as if-then rules for language, content, documentation types and maintenance. Load this skill before you write, change or review documentation, code comments or agent instructions. Project documentation conventions have priority.
---

# Documentation principles

These rules describe how the user wants to write and review documentation.
They apply in each project, private and at work.
Documentation is each text that people or agents read later.
Examples: a README, a docs folder, an ADR, a changelog, a docblock, a `CLAUDE.md`, a `SKILL.md` and a plan.
The rules do not apply to chat replies, commit messages and pull request texts.

## How to use

1. If the project has documentation conventions, follow them. A rule here only fills a gap. Reason: the team agreed on them.
   Examples: a style guide, a template, a glossary.
2. If the task conflicts with a rule, follow the task. Name the conflict to the user.
3. If you review documentation, report each violation with the name of the rule.
4. Do not report a violation that a linter finds, for example Vale or markdownlint.
5. If you are not sure about a language rule, read `references/ste.md`. It shows a bad and a good example for each rule.

## Language

These rules follow ASD-STE100 (Simplified Technical English) without its strict dictionary and its word limits.
They apply in each language, also in German.
If the project has no documentation language, use the language of the existing documentation.

- **Imperative for steps.** Write instructions in the imperative: "Read the file." Not: "You should read the file."
- **One instruction per sentence.** Reason: readers and agents miss the second instruction in a sentence.
- **Short sentences.** Write short sentences with one idea each.
  If ideas depend on each other, for example in an ADR or an explanation, connect them in a paragraph.
  Reason: a chain of separate short sentences hides how the ideas connect.
- **Active voice.** Use the active voice. Reason: the passive voice hides who does the action.
- **One word for one thing.** Use one word for one thing. Do not use synonyms.
  If the project has a glossary, use its word. Reason: a reader takes a synonym for a second thing.
- **Condition first.** Write the condition first, then the instruction: "If the branch is the default branch, stop."
  Reason: the reader knows before the action if it applies.
- **Lists by order.** Use numbered lists for steps in a sequence. Use bullet lists for items without a sequence.
- **Reason over emphasis.** Do not use capital letters or other emphasis to make a rule stronger. Give the reason instead.
  Reason: emphasis wears off, and a reason helps in edge cases.
- **Technical names allowed.** Use technical names, commands and paths without change. Do not apply the strict STE dictionary.
- **No filler.** Do not write an introduction like "This document describes". Do not use marketing words like "powerful" or "seamless".

## Content

- **Only what the code cannot show.** Write down the reason, decisions, rejected options, constraints and external context.
  Example: a ticket, a legal rule or the behavior of an external system.
- **No retelling.** Do not repeat signatures, types, parameter lists or a flow that the code shows.
  Reason: a retelling is the first part of the documentation that becomes wrong.
- **Point, do not copy.** If a value is in a config file, a schema or the code, refer to the file. Do not copy the value.
- **One place for one fact.** Write each fact in one place. Link to it from other places.
  Reason: a team updates only one of two copies.
- **Reader and task first.** Before you write, find out who reads the text and what they want to do next.
  Choose the content and the order for this task.
- **Example for abstract rules.** If a rule is abstract, add a concrete example.
- **No guessed facts.** If a fact is not clear, ask. If you cannot ask, mark it as an open question.
  Reason: wrong documentation does more harm than missing documentation.

## Maintenance

- **Same commit.** If a code change makes documentation wrong, update the documentation in the same commit.
  Reason: a later update does not happen.
- **Delete stale documentation.** If documentation is wrong, correct it or delete it.
- **Current state, not history.** Describe the current state. Do not write "new since" or "before, it was".
  Reason: the history is in git and in the changelog.
- **Report contradictions.** If documentation contradicts the code, tell the user. If the task does not cover it, do not change it.

## Documentation types

- **Documentation types.** Before you write a README, an ADR, a changelog, a docblock or agent instructions, read `references/doc-types.md`.
