# 4.2 Repository

**Function.** Do the reads for one area of data. Map network objects and database objects to models. Send each write to an action. There are three variants of repository:

- **Database only:** local data with no API.
- **Database and network:** offline-first features.
- **Network only:** online features.

**Can use:** its actions and the interfaces of the data sources.

**Do**

- Give only models.
- Map the data in the database closure. Then only models go out of the closure ([section 6](../06-models-and-mappers.md)).
- If the repository has more data than the data source, change the error to a more accurate error. For example, an HTTP 404 response becomes "product not found".
- Use the feature mode in the repository ([section 8](../08-feature-modes.md)).

**Do not**

- Write directly to the database. Each write goes through an action.
- Apply product rules. Product rules are in use cases.
- Call facades, use cases, or the actions of other repositories.
