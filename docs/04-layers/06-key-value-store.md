# 4.6 Key-value store

**Function.** Keep the small values that a feature must save and that do not use the database. Examples are flags, the selected theme, the date of the last sync, and the flag for the first start of the app. The key-value store is also a data source, at the same level as the network and the database ([4.1](01-data-sources.md)). It is behind an interface, and only repositories use it.

**Can use:** only the frameworks of the platform (the settings storage of the platform).

In the app, the key-value store uses the settings storage of the platform. In tests, the fake keeps the values in memory.

**Do**

- Use the key-value store only through a repository, for example a settings repository. The UI calls a facade, and the facade calls the repository.
- Declare each key one time, with its type. Also declare if the key is for the user or for the device.
- Let each feature declare its keys. All features use the same key-value store, but each feature has its keys.
- If the UI must change when a value changes, send an event or give a state from the repository.

**Do not**

- Call the key-value store from a facade or a use case.
- Keep lists in the key-value store, or data that you must sort or examine. The database is the correct location for this data.
- Keep a value that must change together with data in the database. The key-value store and the database cannot use the same transaction. Because of this, one write can be satisfactory and the other write can be unsatisfactory.
- Keep tokens or credentials in the key-value store. The HTTP client does the authentication of requests ([section 14](../14-authentication.md)).

**Rules that are not applicable here.** Writes do not go through repository actions. To set one value is only one step, thus the repository writes directly. The rule of the single writer ([section 7](../07-concurrency.md)) is only for the database. There are no network objects or database objects. The values in the key-value store are the models.

**No decision.** The team did not select which keys are for the device and stay after clear all. An example is the flag for the first start of the app.
