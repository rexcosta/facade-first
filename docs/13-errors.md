# 13. Errors

Each layer maps an error where the error occurs. The layer changes the error to its error type. The facade gives one public error type. The UI does not get an error of the network or of the database.

**Rule for more accurate errors.** The location of an error does not always know the meaning of the error. The HTTP client receives an HTTP 404 response. Only the products repository knows that the response is "product not found". Thus, if the repository has more data about an error, it can change it to a more accurate error.

| Layer | Error that it gives | Example |
| --- | --- | --- |
| Network | The error type of the network layer (internal) | Not found, no permission, no connection, decode error |
| Database | The error type of the database layer (internal) | Save error, not found |
| Repository / action | The public error type, more accurate | The network error "not found" becomes "product not found" (with the ID of the product) |
| Use case | The public error type | Cannot calculate an estimate of the expiry date |
| Facade | Only the public error type | Gives it to the UI with no change |

Errors have types. Each public operation, use case, and repository method declares that its only error type is the public error type. Network data sources declare that their only error type is the error type of the network layer. Thus, the compiler rejects a program that lets a different error go to the UI.

The repository is the last location where errors change. Each repository method ends with a catch-all. The catch-all changes all errors from the layers below the repository into the public error type. Actions and the read and write closures of the database can give all error types. They give the errors from their closure, and only the repository calls them.
