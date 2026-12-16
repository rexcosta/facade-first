# 6. Models and mappers

Only the repository and its actions map data. Use cases and facades do not map data. There are three types of object:

| Type | Example | Made by | Used by |
| --- | --- | --- | --- |
| Network object | A network product object | Network layer | Repository and actions (as input) |
| Database object | A database product object | Database layer | Repository and actions, only in the database closure |
| Model | The product model | Repository | All parts above the repository, and the UI |

Models are values that you cannot change. They do not refer to the database, the network, or a data source type.

## Database objects stay in the database closure

You can use database objects only on the queue or thread of the database. Thus, the database interface lets the repository operate a closure on the database queue. In that closure, the repository reads database objects and maps them to models. Only models go out of the closure.

Actions use the same closure method for writes. The only difference between reads and writes is their sequence ([section 7](07-concurrency.md)).

The closure can give only values that you cannot change. Thus, a database object cannot go out of the closure.

## Rules

- Use one internal mapper for each type change. Put it near the repository (for example, `ProductEntity.apply(_:)` and `ProductEntity.toModel()`).
- Network objects and database objects do not go out of the repository and its actions. Use cases, facades, and the UI do not get them.
- If a facade or a use case must have a different shape of data, it makes that shape from models. It does not use network objects or database objects.
