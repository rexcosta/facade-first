# 5. Rules for dependencies

Calls go down. They do not go up, and they do not go from one facade to a different facade in the same module. If this table does not show a call, do not make that call.

| Part | Can call | Must not call |
| --- | --- | --- |
| UI | Facades (methods, paginators, event streams) | Use cases, repositories, actions, data sources, the HTTP client |
| Facade | Use cases, repositories (of its feature and of other features in the same module), the event hub (to give its events), and facades of other modules behind an interface | A different facade in the same module, actions, data sources, the HTTP client |
| Use case | Repositories, the event hub (to send events) | Facades, actions, data sources |
| Repository | Its actions, the interfaces of the data sources (network, database, key-value store, files) | Facades, use cases, the actions of other repositories |
| Repository action | The database interface (transaction method) and the event hub (to send events after the commit). It receives the network result as input. | Network, repositories, other actions, facades, use cases |
| Data source | Frameworks of the platform, the HTTP client that the app supplies | All parts above it |

Two rules are very important:

- **A facade does not call a facade** in the same module. To get the data of a different feature, go one layer down ([section 10](10-facades-and-other-features.md)).
- **Only its repository calls an action.** Use cases and facades call repository methods. The repository selects the action.
