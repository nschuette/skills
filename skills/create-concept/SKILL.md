---
name: create-concept
description: Turns a requirement or a user story into a concept to discuss with the product manager and the developers before the plan. Writes it to .agent-work/concepts/ in the project. Writes no code. Use only when the user runs /create-concept.
disable-model-invocation: true
argument-hint: "[user story, ticket, file or concept with feedback]"
allowed-tools:
  - Bash(git rev-parse *)
  - Read(~/.claude/skills/create-concept/**)
  - Read(~/.claude/plugins/cache/nschuette/**)
  - Read(~/.claude/plugins/synced/*/nschuette-skills/**)
---

# Create a concept

Requirement: $ARGUMENTS

If the line before is empty or shows a placeholder, the requirement is in the message that started this skill.
The requirement can also come from the conversation before this command. Use all sources.
If there is no requirement in any source, ask for it and stop.
Do not change project code. Do not commit.

A concept describes what the team builds and how, before a plan splits the work into phases.
People discuss it, and days can pass before the plan. Write it for readers who do not know this chat.

## Step 1: Find the folder

1. Get the project root with `git rev-parse --show-toplevel`.
2. The concept folder is `<project root>/.agent-work/concepts/`. It does not depend on the branch.
   Reason: the branch often does not exist yet.
3. If `<project root>/.agent-work/.gitignore` does not exist, create it with the single line `*`.
   Reason: then git ignores the folder and never commits a work file.
4. If the user gives an existing concept, continue with "Update a concept".
5. If the folder contains a concept for the same requirement, ask the user: update it or write a new one.

## Step 2: Read the requirement

1. If the user gives a ticket key, get the ticket with a ticket tool, for example a Jira MCP server.
   If no ticket tool is available, ask the user to paste the ticket text. Stop until the user does.
2. Read all files and links that the user gave. Read them fully.
3. List what the requirement states. Keep the words that set the scope, for example "always" or "for all users".
   Reason: the existing code must not change what the requirement says.

## Step 3: Explore the code

1. Find the code, the data and the interfaces that the requirement touches. Find existing patterns that the solution can follow.
2. If the requirement touches more than a few files, split the exploration into 2 to 5 questions.
   Give each question to a subagent and start the subagents in parallel. Ask for facts with `path:line`, not for a solution.
   If no subagent tool is available, explore the code yourself.
3. Check each fact from a subagent in the code before the concept depends on it.
4. If the skill `coding-principles` is available, load it. Use its rules for the technical decisions.
   If the requirement changes a UI and the skill `ui-principles` is available, load it too.
   If the skill `doc-principles` is available, load it too. Write the concept by its language rules.

## Step 4: Clarify

Ask all questions in one message. Then stop and wait for the answers.

1. Problem: if the requirement does not state the problem or the sign of success, ask for it:
   - Who has which problem, and what do they do today?
   - How do we see that the change helped?

   Do not suggest answers to these two questions. Reason: a suggestion hides that nobody knows the answer.
   "I don't know" is a valid answer. Write "Not known" into the concept and do not ask again.
2. Behavior: ask about gaps and contradictions that change the behavior. Give each question a proposed answer.
3. Scope: if a smaller version solves the problem, propose it and name what it leaves out.
   If the requirement does not solve the problem, tell the user and give the reason.
4. Approach: if there is more than one sensible approach, show 2 or 3 with advantages and risks. Recommend one.
5. If a ticket or another person sets the requirement, do not change it. Turn the gap or the smaller version into a question for the product manager.

If nothing is unclear, do not ask. Continue with step 5.

## Step 5: Write the concept

1. Name the file `YYYY-MM-DD-<slug>.concept.md`. The slug has 2 to 5 words in kebab-case.
2. Use the structure of `assets/concept-template.md`. Follow `references/technical-part.md` for part 2.
3. Write the concept in English. If the user asks for another language, use that language.
   Translate a requirement in another language. Keep the quote in the header in the original language.
4. Write part 1 for a reader who does not know the code. Do not use paths, class names or technical terms.
5. Decide with `references/diagrams.md` if the concept needs a diagram.
6. Give each question and each decision a status: "Open", or "Decided by <person or role>: <result>".
   Only a statement of a person makes a decision "Decided". Your recommendation stays "Open".
   Open points are allowed. Reason: the discussion decides them.

## Step 6: Check the concept

Read the concept again. Fix each problem.

1. Each statement of the requirement is in "Behavior", in "Out of scope" or in a question.
2. Each item of "Behavior" has what it needs in part 2, and part 2 contains nothing that no item needs.
3. Each fact about the current system is true in the code.
4. The line "Open" names exactly the questions and decisions with the status "Open".
5. Part 1 fits on one page. Part 2 has no section without a decision or a contract.
6. The concept contains no phases, no file lists and no code of the solution. Reason: these belong in the plan.

## Step 7: Hand over

1. Tell the user the path of the concept.
2. Name the open points and who can decide each one.
3. Tell the user the next steps:
   - To discuss the concept, copy it into the ticket or the wiki.
     If the concept has a diagram, tell the user that the target must support Mermaid.
     If the user does not tell you to post it, do not post it.
   - To add the feedback, run `/create-concept <path of the concept>` with the feedback.
   - When no point is open, create a branch and run `/create-plan <path of the concept>`.

   In Codex, write `$` in place of `/`.
4. Stop. Do not start the plan. Reason: other people discuss the concept first.

## Update a concept

1. Read the concept and the feedback fully. If there is no feedback, ask for it and stop.
2. Run `git rev-parse HEAD`. If the commit in the header is different, check the facts of part 2 against the code again.
3. Change only what the feedback or the code changes. Set the status of each decided point.
4. If the feedback contradicts a decided point, the code or other feedback, name the contradiction and ask. Do not choose a side.
5. If a decision changes the behavior, the data model or an interface, update each section that depends on it.
6. Update the commit and the date in the header.
7. Do steps 6 and 7. In the hand over, show only what changed.
