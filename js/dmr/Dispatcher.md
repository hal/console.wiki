The dispatcher executes operations against the management endpoint.

# Methods

- `execute(Operation operation, function(ModelNode result) callback)`

  Executes the specified operation. The callback contains just the result w/o surrounding nodes like "outcome".
 
- `executeComposite(Composite composite, function(CompositeResult result) callback)` 

  Executes the specified composite operation.
