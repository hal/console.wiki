Contains static helper methods for dealing with [[ModelNode]]s and [[NamedNode]]s. Some methods accept a `path` parameter. Use this parameter to get a deeply nested model node:
 
```js
var core = hal.core.Core.getInstance();
core.crud.readRecursive("/core-service=management", result => {
    var path = "management-interface/http-interface/allowed-origins";
    hal.dmr.ModelNodeHelper.failSafeList(result, path).forEach(allowedOrigin => {
        console.log(allowedOrigin.asString());     
    });
});
```

# Static Methods

- `asNamedNodes(Property[] properties)`: [[NamedNode]]\[\] - turns the properties into an array of [[NamedNode]]s
- `failSafeGet(ModelNode modelNode, String path)`: [[ModelNode]] - returns the model node for path or an undefined node 
- `failSafeBoolean(ModelNode modelNode, String path)`: [[ModelNode]] - returns `asBoolean()` for the model node and path or `false`
- `failSafeList(ModelNode modelNode, String path)`: [[ModelNode]] - return `asList()` for the model node and path or an empty array 
- `failSafePropertyList(ModelNode modelNode, String path)`: [[ModelNode]] - return `asProperties()` for the model node and path or an empty array
