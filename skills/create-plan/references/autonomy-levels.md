# Autonomy levels

Each phase of a plan has a level. The level tells `implement` how far it can go without the user.
At each level, `implement` runs the automated checks and a review against the plan in each phase.
After the last phase, it does the manual checks. If a fix then changes code of a phase with level 1, it stops before the commit.

| Level | Name | What `implement` does | Condition |
|---|---|---|---|
| 1 | Checked | Stops after the phase. The user reviews the diff. Commits after the approval of the user. | None. |
| 2 | Batch | Commits the phase itself and continues. Stops before a phase with level 1, or at the end. | Tests cover the changed behavior. Lint or type checks run with one command or a hook. |
| 3 | Full plan | Commits the phase itself and continues. Stops only after a phase with level 1, or at the end. The user reviews at the end. | Good test coverage, hooks and clear rules in `CLAUDE.md` or `AGENTS.md`. |

## Choose the level

1. Start with level 1. Reason: it keeps the user in control.
2. If the phase touches one of these areas, use level 1:
   - database migrations and changes to stored data
   - authentication and permissions
   - public APIs and other contracts with other systems
   - payments and other money flows
   Reason: then `implement` stops before the commit, and the user reviews the diff.
3. If the approach of the phase is uncertain, use level 1. Reason: an error in the approach is cheaper to find before the next phase.
4. If the condition of level 2 or 3 is not true for the project, use a lower level.
   If the project has no automated check for the phase, use level 1.
5. If `CLAUDE.md` or `AGENTS.md` of the project sets a maximum level, do not go above it.
6. Use level 2 or 3 only for phases without risk, for example a rename or a new isolated function with tests.

Write the reason in one line, for example "Level 1: changes the permission check".
The user can change each level when they approve the outline or the plan.
