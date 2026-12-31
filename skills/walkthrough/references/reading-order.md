# Reading order and risks

## Reading order

Sort the files in this order. Reason: each group explains the groups after it.

1. Contracts: interfaces, API schemas, routes, events and public types.
2. Data: migrations, models and schemas of stored data.
3. Logic: services, domain classes and functions with the behavior change.
4. Wiring: controllers, configuration, dependency injection and UI components that call the logic.
5. Everything else.

If a file belongs to more than one group, sort it by its first group.
Put each test directly after the code that it tests.
Put generated files, lock files, snapshots and pure renames into "Skip".

## Risks

If a change touches one of these areas, mark it as a risk:

- Authentication and permissions, also a new path to protected data.
- Stored data: migrations, deletes, changes to the format of stored values.
- Public APIs and other contracts with other systems.
- Payments and other money flows.
- Concurrency: locks, queues, retries and caches.
- Error paths: a removed check, a caught exception without handling, a changed default.
- Configuration that differs between environments.

Name the concrete effect, for example "a user without the role can read the export". Do not only name the area.
