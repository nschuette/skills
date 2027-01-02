# Diagrams

Add a diagram only if it shows something faster than the text. Most concepts need none or one.

| Situation | Part | Mermaid diagram |
|---|---|---|
| A process for users branches or has more than one role | 1 | `flowchart` |
| Three or more new or changed tables depend on each other | 2 | `erDiagram` |
| More than two systems or components exchange calls or messages | 2 | `sequenceDiagram` |
| A record has a status with rules for the changes | 2 | `stateDiagram-v2` |

- Put the diagram into the section that it explains. Write one sentence before it that names what the reader sees.
- In part 1, use only product words in the diagram.
- Use the same names in the diagram and in the text. Reason: the reader compares both.
- Use 10 nodes or fewer. If the diagram needs more, show only the part that changes.
- In an `erDiagram`, show only the keys and the relations. Reason: the table in "Data model" contains the columns.
- In a `flowchart`, if a node label contains `(`, `)`, `[`, `]`, `:`, `/` or `<`, put it in double quotes. Reason: Mermaid fails on these characters.
- Do not add colors or styles. Reason: they look different in each tool.
