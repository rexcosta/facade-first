# 4.5 Facade

**Function.** Be the API of the backend for one feature. The UI always calls a facade. It does not call a part below the facade. A facade calls repositories or use cases. It gives models, paginators, and event streams.

**Can use:** use cases, repositories, the event hub, and facades of other modules. The repositories can be of other features in the same module. The app supplies the facades of other modules behind small interfaces.

**Do**

- Send each call to a part below the facade. Usually, one facade method is one call to a repository or a use case.
- Give one public error type.
- Make paginators and give event streams.

**Do not**

- Calculate values or make decisions. A facade only sends calls to other parts.
- Call a different facade in the same module.
- Call the HTTP client or an action directly.

**Cancel.** Only the UI and clear all ([section 15](../15-clear-all.md)) cancel requests. When a screen closes and the UI does not use the result, the UI cancels its request. The backend obeys and stops the request, but it does not cancel a task when a screen closes. But after the network step of a write is satisfactory, the app always saves the data locally, also if the UI cancels. If not, the server and the local database have different data until the next sync.
