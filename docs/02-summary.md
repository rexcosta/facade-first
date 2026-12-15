# 2. Summary

![The UI reaches the backend only through facades](diagrams/backend-layers.svg)

*backend layers · calls run downward, events flow up through the facade*

The UI calls a facade. If a product rule is applicable, the facade calls a use case. If not, the facade calls a repository directly. The repository reads data from the data sources. It maps the data to models in the closure of the database ([section 6](06-models-and-mappers.md)).

The repository sends each database write to one of its actions. It writes to the key-value store directly ([section 4.6](04-layers/06-key-value-store.md)). The action does one transaction through the single writer of the database. After the commit, the action sends an event to the internal event hub. The facade gives these events to the UI as an event stream.

Only models, paginators, events, and the public error type go up to the UI. One entry point builds all these parts.
