# 17. How to make decisions

| When do you… | Do this |
| --- | --- |
| Add a use case? | Only when there is a product rule (a value to calculate, a policy, or a rule that uses data from two repositories). To get, save, or show a list without a rule, the facade calls the repository directly. |
| Write an action and not a repository method? | Each database write (add, change, erase) is an action. The repository writes to the key-value store directly ([4.6](04-layers/06-key-value-store.md)). Reads stay repository methods. If steps must occur together or not at all, put them in one action. |
| Put a network call in an action? | No. The repository gets the data first and gives the result to the action. |
| Make a new facade? | When the product team adds a new feature. When the facade is for two groups of screens that are not related. When it has more than approximately 15 to 20 methods. If two facades always use the data of the other facade, merge them. |
| Use the data of a different feature? | Use the repository of that feature from your facade. If a rule is applicable, use a use case for the two repositories. Do not call the other facade. But you can call a facade of a different module if the app supplies it behind an interface. |
| Select offline-first or online? | If the feature must operate without a connection or show data from storage immediately, select offline-first. If the data is correct only when it comes directly from the server, select online. Use one mode for each feature. |
| Use an event or a monitored state? | Use a monitored state (a stream of models from the database) for "data changed" in offline-first features. If something occurs one time, use an event. If it is a problem when the UI does not get the event, also give it as a state. The UI can read this state. |
| Map an error? | Map it where it occurs, into the error type of that layer. If the repository knows the meaning, it changes the error to a more accurate error. The facade gives only the public error type. |
| Make a type public? | Only facades, models, the public error type, the paginator, event types, and the entry point (with its configuration type and the interfaces of the supplied dependencies). All other types stay internal. If there are many modules, some types are only for the backend package. |
