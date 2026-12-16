# 3. Words and their meanings

| Word | Meaning |
| --- | --- |
| Network object | An object that the app decodes from an API response, for example a network product object. It is internal. It does not go out of the repository. |
| Database object | An object that the database gives, for example a database product object. You can use it only on the queue or thread of the database. It is internal. It does not go out of the database queue. |
| Key-value store | A data source for small values that are not related to other data, for example the settings and flags of a feature. It uses the settings storage of the platform. It has one interface, and each key has a type. It is internal. Only repositories use it. |
| Model | A value that you cannot change, for example the product model. It contains only data. It is the only type of data that goes out of the repository. It is the only type of data that the UI gets. |
| Repository | Does the reads for one area of data and maps the data to models. It sends database writes to its actions. There are three variants: database only, database and network, and network only. |
| Repository action | One write (add, change, or erase) of a repository. One action is one transaction. Only its repository calls it. The team made this name. |
| Use case | A type that applies a product rule. The rule can use data from more than one repository. Do not make a use case that only sends the call to a repository. |
| Facade | The only part of the backend that the UI can call. There is one facade for each feature. It sends calls to repositories and use cases, and it gives models to the UI. |
| Paginator | A public object that loads a list one page at a time. It is the same type for all lists, it keeps a state, and it is safe for concurrency. A facade makes one paginator for each list on the screen. |
| Event | A public value that tells that something occurs, for example "the sync completed" or "the session expired". A facade gives events through a stream. |
| Feature mode | Offline-first or online. Each feature has one mode. The repository of the feature does the mode. The layers above the repository do not know the mode. |
| Single writer | The database makes sure that writes operate one after the other, in the sequence in which the database receives them. Each write is one transaction. |
| Entry point | The one public type that builds all the facades. It contains the parts that all features use, and clear all. |
