A builder to create new [[Operation]]s. Use the [[Core]] class to get an instance of [[OperationBuilder]]: `hal.core.Core.operation(String address, String operation)`.

# Methods

- `build()`: [[Operation]]
- `header(String name, (boolean|int|String) value)`
- `param(String name, (boolean|int|String) value)`
- `payload(ModelNode modelNode)` - use the specified [[ModelNode]] as payload for the operation.
