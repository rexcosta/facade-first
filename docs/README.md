# App Backend Architecture

*The layers of the app below the UI*

The [examples folder](../examples/README.md) will show an example in Swift.

## Sections

- [1. Subject of this document](01-subject.md)
- [2. Summary](02-summary.md)
- [3. Words and their meanings](03-words-and-meanings.md)
- [4. Layers](04-layers/README.md)
  - [4.1 Network and database (data sources)](04-layers/01-data-sources.md)
  - [4.2 Repository](04-layers/02-repository.md)
  - [4.3 Repository action](04-layers/03-repository-action.md)
  - [4.4 Use case](04-layers/04-use-case.md)
  - [4.5 Facade](04-layers/05-facade.md)
  - [4.6 Key-value store](04-layers/06-key-value-store.md)
- [5. Rules for dependencies](05-dependency-rules.md)
- [6. Models and mappers](06-models-and-mappers.md)
- [7. Concurrency and the sequence of writes](07-concurrency.md)
- [8. Feature modes: offline-first and online](08-feature-modes.md)
- [9. Public API and packages](09-public-api-and-packages.md)
- [10. Facades and the data of other features](10-facades-and-other-features.md)
- [11. Paginator](11-paginator.md)
- [12. Events and notifications](12-events.md)
- [13. Errors](13-errors.md)
- [14. Authentication and sessions](14-authentication.md)
- [15. Clear all](15-clear-all.md)
- [16. Example: the Products feature](16-example-products.md)
- [17. How to make decisions](17-decision-guide.md)
- [18. Items without a decision](18-open-items.md)
