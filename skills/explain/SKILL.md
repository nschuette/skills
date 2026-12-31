---
name: explain
description: Explains a feature, a workflow or a part of the code for onboarding. Writes the explanation with Mermaid diagrams and path:line references to .agent-work/explain/ in the project. Writes no code. Use only when the user runs /explain.
disable-model-invocation: true
argument-hint: "[feature, workflow or question]"
allowed-tools:
  - Bash(git rev-parse *)
  - Bash(git branch --show-current)
  - Bash(git diff *)
  - Bash(git log *)
  - Read(~/.claude/skills/explain/**)
  - Read(~/.claude/plugins/cache/nschuette/**)
  - Read(~/.claude/plugins/synced/*/nschuette-skills/**)
---

# Explain the code

Topic: $ARGUMENTS

If the line before is empty or shows a placeholder, the topic is in the message that started this skill.
The topic can also come from the conversation before this command. Use all sources.
If there is no topic in any source, ask for it and stop.
Do not change project code. Do not commit.

## Step 1: Find the folder

1. Get the project root with `git rev-parse --show-toplevel`.
2. The explanation folder is `<project root>/.agent-work/explain/`.
3. If `<project root>/.agent-work/.gitignore` does not exist, create it with the single line `*`.
   Reason: then git ignores the folder and never commits a work file.
4. Choose a slug with 2 to 5 words in kebab-case. The file is `<slug>.explain.md`.
5. If the user names another target folder, for example `docs/`, write the file there. Do not commit it.

## Step 2: Check an existing explanation

If the folder has an explanation of the same topic, read it.

1. Get the commit from its header.
2. Run `git diff --stat <commit>..HEAD -- <files that the explanation refers to>`.
3. If no file changed, show the path and the summary of the explanation. Stop.
4. Otherwise update only the sections that refer to a changed file. Continue with step 4 for these sections.

## Step 3: Set the scope

1. If the topic covers more than one workflow, for example "explain the project", propose 2 or 3 narrower topics. Stop and wait for the choice.
   Reason: an explanation of everything explains nothing in detail.
2. If the topic is clear, do not ask.

## Step 4: Follow the code

1. Find the entry points, for example a route, a command, an event listener, a job or a UI action.
2. Follow the flow from each entry point through the code. Note each step with `path:line`.
3. Find the data that the flow reads and writes: tables, models, caches, external systems.
4. Collect the terms of the code and their meaning in the domain.
5. Note each question that the code does not answer. Do not guess an answer.
   Example: why a check exists, or which system calls an endpoint.

## Step 5: Write the explanation

1. Choose the diagrams with `references/diagrams.md`.
2. Write the file with the structure of `assets/explain-template.md`.
3. Write in the language of the user. Reason: the user reads the explanation, not a later session.
4. If the skill `doc-principles` is available, load it. Follow its language rules.
   Connect ideas that depend on each other in a paragraph. Reason: an explanation needs the connections.

## Step 6: Check the explanation

1. Open each `path:line` reference. If it does not show what the text says, correct the text.
2. Check that each Mermaid diagram uses only names from the text. Reason: the reader compares the diagram with the text.
3. Remove each sentence that only repeats the code.

## Step 7: Hand over

1. Tell the user the path of the file.
2. Give the summary of the explanation in 3 sentences.
3. Name the first place in the reading path.
4. Name the open questions.
