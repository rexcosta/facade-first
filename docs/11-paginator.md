# 11. Paginator

A facade gives a paginator for each list that has pages. The paginator is one public type that keeps a state. It has the same shape for all lists and for the two feature modes.

## How the paginator operates

- The facade makes the paginator and gives it a closure that loads pages from the repository. The paginator does not know about the network or the database.
- Only the paginator and the closure know the cursor (page number, offset, or server token). The UI does not get it.

## Rules

- **Do not load a page two times.** The paginator has a guard that stops a second call while a page loads. Safety for concurrency is not sufficient. While the paginator waits for the network, other calls can operate. Then two calls can start a network request.
- **Use one paginator for each list on the screen.** Make a new paginator each time. Do not use it on more than one screen. Do not keep it in the facade.
- **Paginators after clear all.** After clear all, you cannot use the paginators from before clear all ([section 15](15-clear-all.md)). Make new paginators or set them to their initial state.
