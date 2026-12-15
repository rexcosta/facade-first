# 4.1 Network and database (data sources)

**Function.** Connect to the external systems: the HTTP API, the database, and other storage (files and the key-value store, [section 4.6](06-key-value-store.md)). Each data source has an interface and gives its objects. The API gives network objects. The database gives database objects.

**Can use:** the frameworks of the platform and the HTTP client that the app supplies. It cannot use the layers above it in the backend.

**Do**

- Put each data source behind an interface (products API, database, `KeyValueStore`).
- Give the objects of the data source (network objects and database objects).
- Map the errors of the platform to the error type of the layer. Do this where the errors occur.
- Make the database the single writer. Give it a method that operates a closure as one transaction.

**Do not**

- Give models to the layers above the data sources. Only the repository maps data to models.
- Contain product rules or data about features.
- Let database objects go out of the database queue.

**Migrations.** The database layer does the schema migrations. This document does not tell how to write migrations and their tests. The team will make a decision about this subject at a different time.
