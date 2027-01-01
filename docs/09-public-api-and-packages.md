# 9. Public API and packages

If possible, the backend is a package. Only six groups of types are public. All other types are internal. Thus, the compiler makes the UI obey the rules for dependencies.

| Public | Internal |
| --- | --- |
| Facades | Use cases |
| Models | Repositories |
| The public error type | Repository actions |
| Paginator | Network, database, and key-value store interfaces, and the types that do them |
| Event types | Network objects and database objects |
| The entry point (with its configuration type and the interfaces of the supplied dependencies) | Mappers, the event hub |

## The entry point

One entry point builds all the parts from the dependencies that the app supplies. Then it gives the facades to the app. Its configuration type is public. The interfaces of the supplied dependencies (for example, the HTTP client) are also public. They are part of the signature of the entry point.

## Packages with many modules

The backend can have many modules in one package, for example a module that all features use and one module for each feature. Some types are necessary for other modules in the package, but the app must not use them. Only the backend package can use these types. Public is only for the six groups of types in the table.
