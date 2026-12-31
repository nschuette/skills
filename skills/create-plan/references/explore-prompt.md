# Explore prompt

Give this prompt to each explore subagent. Replace the placeholders.

````markdown
Answer one question about the code. Do not change files.

Project root: <path>
Question: <one question, for example "Where does the code calculate the invoice total today?">
Context: <the task in one sentence>

1. Search the code for the answer. Read the files that you find.
2. Report only facts. Give each fact with `path:line`.
3. Report existing patterns that a change could follow, with `path:line`.
4. Report the tests that cover this code, with their path.
5. If the code does not answer the question, write "Not found" and where you searched.

Do not propose a solution. Do not judge the code.
Reason: the plan chooses the approach, and a proposal here narrows the choice.
Keep the answer to 40 lines or fewer.
````
