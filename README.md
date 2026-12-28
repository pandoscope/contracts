# contracts

[Contracts](docs/glossary/contracts.md) that services answer over HTTP,
so a front end can combine them without translating and without
holding their data or their credentials.

- [SEARCH.md](SEARCH.md): the [search contract](docs/glossary/search-contract.md), version 1 (draft). One search
  request and one answer that every searchable service implements, so a front end can query several services at
  once and merge their results.
- [ACTIONS.md](ACTIONS.md): the [actions contract](docs/glossary/actions-contract.md), version 1 (draft). One way
  to act on items in the service where they live; the first action is a label.
- [COMMON.md](COMMON.md): what both share: tokens, items, service names, the home of an item, errors and logs.
- [model.json](model.json): the shared embedding model and word handling of the search contract, the one place
  they are defined.

Search reads and actions write. They are separate interfaces with separate tokens.

Status: draft. Planned: a JSON Schema for requests and answers, and a conformance test a service runs against
itself.
