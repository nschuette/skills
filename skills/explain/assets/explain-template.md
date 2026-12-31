# <Topic>

Question: <the topic of the user> · Branch: <branch> · Commit: <short hash> · Date: <YYYY-MM-DD>

## Summary

3 sentences: what the feature does, where it starts and which data it changes.

## Entry points

- `path:line`: <route, command, job, event or UI action>

## Flow

```mermaid
sequenceDiagram
    <diagram of the main flow>
```

1. <step of the flow>. `path:line`
2. ...

## Data

Only if the flow reads or writes stored data. Otherwise remove this section.

```mermaid
erDiagram
    <tables or models of the flow>
```

## Glossary

| Term in the code | Meaning in the domain |
|---|---|
| `<name>` | <meaning> |

## Reading path

1. `path:line`: <why to read this place, and in which order>

5 to 10 places.

## Open questions

- <question that the code does not answer>

If there are no open questions, write "None".
