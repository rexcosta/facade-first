# 12. Events and notifications

The UI reads from only three items: facade methods, paginators, and events. There are two types of notification.

| Type | Example | Method | Available in |
| --- | --- | --- | --- |
| Data changed | The product list changed | The repository monitors the database and maps the results to models. The facade gives them as a stream | Offline-first features |
| Something occurs | The sync completed, the session expired, the app could not send a file | The facade gives an event stream | All features |

![Events go through one event hub, and a facade gives only its events](diagrams/path-of-an-event.svg)

*path of an event · senders, the event hub, facades, UI subscribers*

Actions and use cases send events to the one event hub. Each facade gives only the events of its feature, and each subscriber gets a different stream.

## Rules

- **Events are public models.** They are values that contain IDs or models. They do not contain network objects or database objects.
- **An internal event hub sends the events.** There is one event hub for all of the backend. The entry point contains it. Each feature declares its event type. Actions and use cases send events to the event hub. A facade gives only the events of its feature to the UI.
- **Send an event only after the commit of the write transaction.** An event must not tell about data that the database can roll back.
- **Each subscriber gets a different stream.** A stream sends each value to only one subscriber. Thus, the event hub keeps one stream for each subscriber and sends each event to all of them.
- **Do not use events to send commands.** The UI calls facade methods to start tasks. It does not send events to start tasks.
- **A subscriber does not get the events from before its start.** Some events are very important, for example "logged out" or "session expired". A facade also gives these events as a state that the UI can read.
- **A notification method of the platform must be internal.** The event hub can use it, but the public API does not show it.
