# Language examples

One bad and one good example for each language rule in `SKILL.md`.
The last section shows the content rule "Only what the code cannot show".

## Imperative for steps

- Bad: "You should run the migration before the deploy."
- Good: "Run the migration before the deploy."

## One instruction per sentence

- Bad: "Run the tests and, if they pass, commit the change and push the branch."
- Good: "Run the tests. If they pass, commit the change. Push the branch."

## Short sentences

- Bad: "The import job, which runs each night and reads the files from the SFTP server that the partner provides, writes the orders into the database."
- Good: "The import job runs each night. It reads the files from the SFTP server of the partner. It writes the orders into the database."

## Active voice

- Bad: "The cache is cleared after each deploy."
- Good: "The deploy script clears the cache after each deploy."

## One word for one thing

- Bad: "Create a plan. Then check the spec against the code. Update the proposal if needed."
- Good: "Create a plan. Then check the plan against the code. If needed, update the plan."

## Condition first

- Bad: "Stop the import if the file is empty."
- Good: "If the file is empty, stop the import."

## Lists by order

- Bad: a bullet list for install steps. The reader cannot see that the order matters.
- Good: a numbered list for install steps. A bullet list for the supported databases.

## Reason over emphasis

- Bad: "NEVER edit the generated files!"
- Good: "Do not edit the files in `gen/`. Reason: `make generate` overwrites them."

## No filler

- Bad: "This document describes the powerful new export feature, which seamlessly integrates with your workflow."
- Good: "The export writes all orders of a month into a CSV file."

## Only what the code cannot show

- Bad: `// Loop over the users and check the flag.`
- Good: `// The partner API rejects batches over 100 items, so we send chunks.`
