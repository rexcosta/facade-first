# 18. Items without a decision

The team did not make a decision about these items. Until there is a decision, tell the team about them in a review. Do not make a local rule.

- [ ] **Test procedure for each layer.** *Not a decision:* use fakes for the network and database interfaces. Use a database in memory for the tests of repositories and actions. This is only a start.
- [ ] **Configuration and environments.** How does the entry point get the environment data (server URLs and flags)?
- [ ] **Rules for logs.** Which layers write which data to the log? There is one rule: do not write tokens or personal data to the log.
- [ ] **Rules for names and folders.** The last part of type names (`Repository`, `Action`, `UseCase`, `Facade`) and the folder layout for each feature. *Not a decision:* the list that follows is a possible rule. It uses the names of the Swift example.
  - **Facade:** the name of the feature for more than one item and `Facade`, for example `ProductsFacade` ("Products", not "Product").
  - **Repository:** the name of the feature and `Repository`, for example `ProductsRepository`.
  - **Repository action:** a verb, the object, and `Action`, for example `UpdateProductAction`. The name tells the one write that the action does.
  - **Use case:** a verb, the object, and `UseCase`, for example `EstimateExpirationUseCase`. The name tells the product rule.
  - **Objects:** the model has no last part (`Product`). The network object has `DTO` (`ProductDTO`). The database object has `Entity` (`ProductEntity`).
  - **Other types:** the interface of a network data source has `API` (`ProductsAPI`). The event type has `Event` (`ProductsEvent`).
  - **Methods:** a read has a noun as its name (`product(id:)`). A write has a verb (`update(_:)`). A facade method has the same name as the repository method or use case that it calls.
  - **Folders:** one folder for each feature, and one `Core` folder for the parts that all features use (database, network, key-value store, event hub, paginator, errors, entry point).
  - **Folders in a feature:** the facade file, then `UseCases`, `Repository` (with `Actions` and the mappers), `DataSources`, and `Models` (with the event type).
  - **Files:** one type in each file. The file has the name of the type.
- [ ] **Rules for changes without a network connection.** Where does the app keep the writes that wait for the server? How does the app try them again and make them agree with the data on the server?
- [ ] **Keys for the device.** Which keys of the key-value store are for the device and stay after clear all ([section 4.6](04-layers/06-key-value-store.md))?
- [ ] **Schema migrations.** How does the team write migrations and their tests ([section 4.1](04-layers/01-data-sources.md))?
