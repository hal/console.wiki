A dynamic model representation node object.

# Properties

- `defined`: boolean
- `failure`: boolean - `true` if the model node has an `outcome` other than `success`
- `failureDescription`: String

# Static Methods

- `create()`: [[ModelNode]] - static method to create a new model node.
- `fromBase64(String encoded)`: [[ModelNode]] - static method to decode a base64 encoded model node.

# Methods

- `add()` - add a node to the end of this node's value list and return it. If the node is undefined, it will be initialized to be of type `list`.
- `asBoolean()`: boolean
- `asInt()`: int
- `asList()`: [[ModelNode]]\[\]
- `asObject()`: [[ModelNode]]
- `asProperties()`: [[Property]]\[\]
- `asProperty()`: [[Property]]
- `asString()`: String
- `clear()` - clear this node's value and change its type to `undefined`.
- `clone()`: [[ModelNode]]
- `get(String name)`: [[ModelNode]] - get the child of this node with the given name. If no such child exists, create it. If the node is undefined, it will be initialized to be of type `object`. When called on property values, the name must match the property name.
- `has(String key)`: boolean - determine whether this node has a child with the given name. Property node types always contain exactly one value with a key equal to the property name.
- `hasDefined(String key)`: boolean - determine whether this node has a defined child with the given name. Property node types always contain exactly one value with a key equal to the property name.
- `setBoolean(boolean value)`
- `setEmptyObject()` - change this node's value to an empty list.
- `setEmptyList()` - change this node's value to an empty object.
- `setExpression(String expression)`
- `setInt(int value)`
- `setNode(ModelNode value)`
- `setProperty(Property value)`
- `setString(String value)`
- `toString()`: String - get a human-readable string representation of this model node, formatted nicely (possibly on multiple lines).
- `toJSONString()`: String - get a compact (one line) JSON string representation of this model node. 
- `toBase64String()`: String