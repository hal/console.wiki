Class which contains generic CRUD methods to add, read, update and remove (singleton) resources. Some methods methods just execute the underlying DMR operations, but some methods also interact with the user by showing (confirmation) dialogs.

# Methods

- `addDialog(string type, (AddressTemplate|ResourceAddress|string) address, string[] attributes, function(string name, ResourceAddress address) callback)` 

  Opens an add-resource-dialog for the given resource type. The dialog contains fields for all required request properties. When clicking "Add", a new resource is added using the specified address. After the resource has been added a success message is fired and the specified callback is executed.

  - `type`: string - the human readable resource type used in the dialog header and success message
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the add operation
  - `attributes`: string\[\] - additional attributes (besides the required attributes) which should be part of the add resource dialog
  - `callback`: function(string name, [[ResourceAddress]] address) - the callback executed after the resource has been added 
  
- `add(string type, string name, (AddressTemplate|ResourceAddress|string) address, ModelNode payload, function(string name, ResourceAddress address) callback)`

  Executes an add operation using the specified name and payload. After the resource has been added a success message is fired and the specified callback is executed.
  
  - `type`: string - the human readable resource type used in the dialog header and success message
  - `name`: string - the resource name which is part of the add operation
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the add operation
  - `payload`: [[ModelNode]] - the optional payload of the add operation (may be `null` or undefined)
  - `callback`: function(string name, [[ResourceAddress]] address) - the callback executed after the resource has been added 

- `addSingletonDialog(string type, (AddressTemplate|ResourceAddress|string) address, string[] attributes, function(ResourceAddress address) callback)`

  Opens an add-resource-dialog for the given singleton resource type. The dialog contains fields for all required request properties. When clicking "Add", a new singleton resource is added using the specified address template. After the singleton resource has been added a success message is fired and the specified callback is executed.

  - `type`: string - the human readable resource type used in the dialog header and success message
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the add operation
  - `attributes`: string\[\] - additional attributes (besides the required attributes) which should be part of the add resource dialog
  - `callback`: function([[ResourceAddress]] address) - the callback executed after the singleton resource has been added 
  
- `addSingleton(string type, (AddressTemplate|ResourceAddress|string) address, ModelNode payload, function(ResourceAddress address) callback)`

  Executes an add operation using the specified payload. After the resource has been added a success message is fired and the specified callback is executed.
  
  - `type`: string - the human readable resource type used in the dialog header and success message
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the add operation
  - `payload`: [[ModelNode]] - the optional payload of the add operation (may be `null` or undefined)
  - `callback`: function([[ResourceAddress]] address) - the callback executed after the singleton resource has been added 

- `read((AddressTemplate|ResourceAddress|string) address, function(ModelNode result) callback)`

  Executes a `read-resource` operation on the specified address and passes the result to the specified callback.
  
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the `read-resource` operation
  - `callback`: function([[ModelNode]] result) - the callback which gets the result of the `read-resource` operation
  
- `readRecursive((AddressTemplate|ResourceAddress|string) address, function(ModelNode result) callback)`

  Executes a recursive `read-resource` operation on the specified address and passes the result to the specified callback.
  
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the `read-resource` operation
  - `callback`: function([[ModelNode]] result) - the callback which gets the result of the `read-resource` operation
  
- `readChildren((AddressTemplate|ResourceAddress|string) address, string resource, function(Property[] children) callback)`

  Executes a `read-children-resources` operation on the specified address and passes the result as [[Property]]\[\] to the specified callback.
  
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the `read-children-resources` operation
  - `resource`: string - the child resource (not human readable, but the actual child resource name!)
  - `callback`: function([[Property]]\[\] children) - the callback which gets the result of the `read-children-resources` operation as [[Property]]\[\]

- `save(string type, string name, (AddressTemplate|ResourceAddress|string) address, {"key": <value>} changeSet, function() callback)`

  Writes the changed values to the specified resource. After the resource has been saved a standard success message is fired and the specified callback is executed. If the change set is empty, a warning message is fired and the specified callback is executed.

  - `type`: string - the human readable resource type used in the success message
  - `name`: string - the resource name
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the operation
  - `map`: {"key": <value>} - a key value map containing the changes to the resource
  - `callback`: function() - the callback executed after the resource has been saved

- `saveSingleton(string type, (AddressTemplate|ResourceAddress|string) address, {"key": <value>} changeSet, function() callback)`

  Writes the changed values to the specified singleton resource. After the resource has been saved a standard success message is fired and the specified callback is executed. If the change set is empty, a warning message is fired and the specified callback is executed.

  - `type`: string - the human readable resource type used in the success message
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the operation
  - `map`: {"key": <value>} - a key value map containing the changes to the resource
  - `callback`: function() - the callback executed after the singleton resource has been saved

- `remove(string type, string name, (AddressTemplate|ResourceAddress|string) address, function() callback)`

  Shows a confirmation dialog and removes the resource if confirmed by the user. After the resource has been removed a success message is fired and the specified callback is executed.

  - `type`: string - the human readable resource type used in the success message
  - `name`: string - the resource name
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the operation
  - `callback`: function() - the callback executed after the resource has been removed

- `removeSingleton(string type, (AddressTemplate|ResourceAddress|string) address, function() callback)`

  Shows a confirmation dialog and removes the singleton resource if confirmed by the user. After the resource has been removed a success message is fired and the specified callback is executed.

  - `type`: string - the human readable resource type used in the success message
  - `name`: string - the resource name
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|string) - the fq address for the operation
  - `callback`: function() - the callback executed after the singleton resource has been removed
