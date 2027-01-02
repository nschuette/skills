# Technical part

Part 2 contains what is expensive to change later: data, contracts and behavior on errors.
Write a section only if the change touches its topic. Delete the other sections.

## Data model

- Give each new or changed table with column, type and meaning.
- Name the indexes and the query that needs each index.
- Name the constraints. If a foreign key is missing on purpose, give the reason.
- Tell what happens to existing data: migration, default value or no change.

## Interfaces

Interfaces are endpoints, events, messages, commands and files that another system or a UI uses.

- For each endpoint: method, path, parameters with their rules, one example request and one example response.
- For each event or message: name, trigger and payload.
- If an interface changes, tell if existing clients continue to work.

## Error cases

- Give each case with the response and the message or the behavior.
- Cover invalid input, missing permission, no result and a failure of a dependency.
- Tell what happens to the main action if a side effect fails. Example: an order is saved, but its log entry is not.
- Use the error format and the messages that the project already has.

## Permissions and data volume

- Name who can read and who can change the data.
- Name personal or secret data, and how long the system keeps it.
- Estimate the volume if it affects an index, paging or a cleanup job. Mark an estimate as an estimate.
