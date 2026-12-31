# Diagrams

## Choose the diagram

| Question | Mermaid diagram |
|---|---|
| Which component calls which component, in which order? | `sequenceDiagram` |
| Which branches does the logic have? | `flowchart` |
| Which values does a status field have, and what changes it? | `stateDiagram-v2` |
| Which tables or models does the flow use? | `erDiagram` |
| How do the objects relate? | `classDiagram` |

- Use one diagram for one question.
- If a flow has no branches and fewer than 4 steps, use a numbered list instead.

## Keep diagrams readable

- Use 15 nodes or fewer. If a diagram needs more, split it into two diagrams.
  Reason: the reader cannot follow a large diagram in an editor preview.
- Use the names of the code for nodes. Use the same name in the text.
- In a `flowchart`, if a node label contains `(`, `)`, `[`, `]`, `:`, `/` or `<`, put it in double quotes. Reason: Mermaid fails on these characters.
- In a `sequenceDiagram`, do not put the message text in quotes. Reason: Mermaid shows the quotes as text.
- Do not add colors or styles. Reason: they look different in each editor.
- In a `sequenceDiagram`, show only calls between components. Do not show calls inside one class.
