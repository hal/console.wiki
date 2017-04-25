A builder to create new [[Operation]]s. Use the class [[Core]] to get an [[OperationBuilder]]: 

```js
var core = hal.core.Core.getInstance();
var op = core.operation("/", "read-resource")
    .param("attributes-only", true)
    .param("include-runtime", true)
    .build();
```

# Methods

- `build()`: [[Operation]]
- `header(String name, (boolean|int|String) value)`
- `param(String name, (boolean|int|String) value)`
- `payload(ModelNode modelNode)` - use the specified [[ModelNode]] as payload for the operation.
