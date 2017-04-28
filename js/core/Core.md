The main entry point to the JavaScript API with properties and methods to access all relevant parts of the API.

# Properties

- `crud`: [[CrudOperations]]
- `dispatcher`: [[Dispatcher]]
- `endpoints`: [[Endpoints]]
- `environment`: [[Environment]]
- `metadataProcessor`: [[MetadataProcessor]]
- `metadataRegistry`: [[MetadataRegistry]]
- `statementContext`: [[StatementContext]]

# Static Methods

- `getInstance()`: [[Core]] - static method to get the singleton instance

# Methods

- `form((Metadata|AddressTemplate|String) metadata)`: [[FormBuilder]] - returns a new form builder for a [[ModelNode]]
- `operation((AddressTemplate|ResourceAddress|String) address, String operation)`: [[OperationBuilder]] - returns a new operation builder
- `namedForm((Metadata|AddressTemplate|String) metadata)`: [[FormBuilder]] - returns a new form builder for a [[NamedNode]]
- `namedTable((Metadata|AddressTemplate|String) metadata)`: [[TableBuilder]] - returns a new table builder for a [[NamedNode]]
- `table((Metadata|AddressTemplate|String) metadata)`: [[TableBuilder]] - returns a new table builder for a [[ModelNode]]
