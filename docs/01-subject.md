# 1. Subject of this document

This document gives the rules for the backend of the app. The backend contains all the layers of the app below the UI. When you read this document, you can find the correct layer for a new program part. You can also find which parts it can call and which parts it must not use. You can use these rules with all programming languages. The [examples folder](../examples/README.md) will give an example in Swift.

**This document is about these items:**

- Data sources (network, database, and other storage)
- Repositories and repository actions
- Use cases and facades
- The public API of the backend module
- Concurrency, mappers, errors, events, and paginators
- Authentication in the HTTP client
- Clear all

**This document is not about:** the UI (screens, view models, and navigation) and the server. In this document, the UI only calls facades and uses paginators and events.

The decisions in this document are rules of the team. [Section 18](18-open-items.md) shows the items that do not have a decision.
