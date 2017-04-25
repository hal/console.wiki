The main entry point to the JavaScript API with properties to access all relevant parts of the API.

# Properties

- `crud`: [[CrudOperations]]
- `dispatcher`: [[Dispatcher]]
- `environment`: [[Environment]]
- `metadataRegistry`: [[MetadataRegistry]]
- `statementContext`: [[StatementContext]]

# Static Methods

- `getInstance()`: [[Core]] - static method to get the singleton instance

# Methods

- `operation(String address, String operation)`: [[OperationBuilder]] - returns a new operation builder
- `form((Metadata|AddressTemplate|String) metadata)`: [[FormBuilder]] - returns a new form builder for a [[ModelNode]]
- `namedForm((Metadata|AddressTemplate|String) metadata)`: [[FormBuilder]] - returns a new form builder for a [[NamedNode]]
