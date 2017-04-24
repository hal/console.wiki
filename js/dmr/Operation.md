Represents a DMR operation. You must use an instance of [[OperationBuilder]] to create a new operation: 
 
```
var core = hal.core.Core.getInstance();
var op = core.operation("read-resource", "/")
    .param("attributes-only", true)
    .param("include-runtime", true)
    .build();

core.dispatcher.execute(op, function(result) {
    console.log(result.toString()); 
});
```

# Base Class

- [[ModelNode]]

# Properties

- `address`: [[ResourceAddress]]
- `header`: [[ModelNode]]
- `name`: String
- `parameter`: [[ModelNode]]
- `roles`: String\[\]

# Methods

- `asCli()`: String - returns the CLI representation of the operation
- `toString()`: String - returns a string representation of the operation
