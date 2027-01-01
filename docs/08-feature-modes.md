# 8. Feature modes: offline-first and online

Each feature declares one mode. The repository of the feature does this mode. Use cases, facades, and the UI do not know the difference. In the two modes, they get the same models, paginators, and errors.

![The feature mode changes the path below the repository, not the result](diagrams/feature-modes.svg)

*feature modes · the path of a network result in each mode*

The two modes use different paths below the repository. The layers above the repository get the same result.

|  | Offline-first | Online |
| --- | --- | --- |
| Source of reads | The database | The network response |
| Network result | An action saves it. Then the repository reads it from the database. | The repository maps it to models and gives them directly. |
| Operates without a network connection | Yes | No |
| Repository variant | Database and network | Network only |
| Monitor "data changed" | Available (monitor the database) | Not available. Load the data again. |
| Paginator closure | Get the page. An action adds it to the database. Then read the items from the database. | Get the page. Then add its items in memory. |

**Do not use two modes in one feature.** If the product list is offline-first and the screen for one product is online, the two screens can show different data for the same item. Select one mode for all of the feature.

A feature with only local data (no API) uses a database-only repository. It operates as an offline-first feature without the network step.

**Writes in an offline-first feature.** The developer selects one procedure for the feature. The developer can save locally first and then sync, or send to the network first and then save. Network-first is easier, but a change is possible only with a network connection. Local-first operates without a connection, but it must have rules for writes that wait and for different data. These rules do not have a decision ([section 18](18-open-items.md)).
