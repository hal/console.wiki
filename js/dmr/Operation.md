Represents a DMR operation. Use the class [[Core]] to get an [[OperationBuilder]] and build new operations: 
 
```js
var core = hal.core.Core.getInstance();
var op = core.operation("/", "read-resource")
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
