# 10. Facades and the data of other features

There is one facade for each feature of the product team (for example products, orders, and session). There is not one facade for each screen or for each table. The entry point of a module makes all the facades of that module.

- A facade can use many repositories and use cases. A facade is not always for only one repository.
- The entry point contains the parts that all features use. These parts are the HTTP client that the app supplies, the database, the key-value store, the event hub, and clear all.

## Data of a different feature in the same module

Facades do not call other facades. If one feature must have the data of a different feature, go one layer down:

| Task | Do this |
| --- | --- |
| Read the data of a different feature | The facade uses the repository of the other feature directly. All parts of the module can use its repositories. |
| Use the data of two features with a product rule | A use case uses the two repositories. The facade calls the use case. |
| Do something when a different feature changes | Monitor the internal event hub. |

![A facade gets the data of a different feature from its repository](diagrams/data-of-a-different-feature.svg)

*data of a different feature · two permitted paths, one call that is not permitted*

The facade of feature A can use the repository of feature B directly or through a use case. It must not call the facade of feature B.

## Facades of other modules

The facade of a different module is the only public API of that module. Thus, a facade can use the facade of a different module. Supply it when the app builds the backend. If possible, put it behind a small interface that has only the necessary methods. The dependency goes in one direction: two modules do not use each other.

## When to divide a facade

- It is for two groups of screens that are not related.
- It has more than approximately 15 to 20 methods.

If two facades always use the data of the other facade, they are almost always one feature. Merge them. Do not connect them.
