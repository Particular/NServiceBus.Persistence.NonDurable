# Engineering context

## About this repository

This repository implements in-memory persistence for NServiceBus.

- `src/` — implementation and tests
- `.github/workflows/` — CI pipelines

## Start here

- [Component documentation](https://docs.particular.net/persistence/non-durable/) — when to use in-memory persistence and what it stores
- [Repository README](../README.md) — package overview and support links
- [Contributing](https://docs.particular.net/platform/contributing) — contribution process

## Upstream contracts

- [NServiceBus: for downstream components](https://github.com/Particular/NServiceBus/blob/master/docs/README.md#for-downstream-components) — the Core contracts relevant to this component

## Decisions and rationale

- [Architecture and design decisions](decisions/)

### Decisions recorded in pull requests

- Tie the lock identity to the stored saga's lineage so completion and recreation cannot reuse the old lock — [#623](https://github.com/Particular/NServiceBus.Persistence.NonDurable/pull/623)

Keep this index current when a canonical source is added, replaced, or retired; link, do not copy.
