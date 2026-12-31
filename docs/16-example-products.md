# 16. Example: the Products feature

Products is an offline-first feature. Reads come from the database. Actions save the network results, and then the repository reads them from the database. The product model contains an ID, a name, and the date of storage. It also contains the shelf life in days at the reference temperature and the timestamp of the last change. The Swift example in the [examples folder](../examples/README.md) will show each procedure of this section in Swift.

## (a) Get a product by its ID: from the facade to the repository, with no use case

There is no product rule, thus there is no use case. The repository reads from the database and maps the data in the closure, thus only the product model goes out. If the database does not contain the product, the repository gets it from the network. Then the repository saves it through an action and reads it from the database. A network "not found" error becomes "product not found". The repository changes all other errors to the public error type.

## (b) Estimate of the expiry date: a use case

This is a product rule, thus it is a use case. The use case uses only models. It reads the product through the repository. Then it calculates an estimate of the date from the date of storage, the shelf life, and the temperature. The formula in the Swift example is only an example.

## (c) Change a product: repository, action, transaction of the single writer, then an event

The repository does the network part first. Then it gives the result to the action. The action does one transaction and rejects a write if its timestamp is before the timestamp in the database. It sends the event only after the commit. This feature uses network-first. A different offline-first feature can save locally first and sync after ([section 8](08-feature-modes.md)).

## (d) The paginator of the Products feature

The repository supplies one page. The facade puts the page method of the repository into a paginator. Products is offline-first. Thus, the repository gets each page, an action adds it to the database, and the repository reads it from the database.

## The facade

Each method of the products facade sends one call to one part:

- "Get by ID" and "change" go to the repository.
- The call for an estimate of the expiry date goes to the use case.
- The products paginator uses the page method of the repository.
- The event stream sends only the events of the Products feature from the event hub.

The UI uses only the facade, the product model, the products paginator, the Products events, and the public error type. The UI gets one paginator from the facade for each list on the screen. Then the UI tells the paginator to load the next page.
