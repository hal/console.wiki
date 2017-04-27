A builder to create new [[forms|Form]]. By default the builder will create a form to view and modify a resource. The form will include all attributes which are not marked as runtime-only or deprecated. 

Use the methods in [[Core]] to get a [[FormBuilder]]: 

```js
var core = hal.core.Core.getInstance();
var form = core.form("{selected.profile}/subsystem=request-controller")
    .onSave((f, changedValues) => {
        // use CrudOperations to persist the changes
    })
    .build();
```

# Methods

- `addOnly()` - creates a form which can only be used to add new models
- `build()` - builds and returns the form
- `exclude(String[] attributes)` - exclude the specified attributes
- `fromRequestProperties()` - same as `addOnly()` but include all required request properties from the `add` operation
- `include(String[] attributes)` - include the specified attributes
- `includeRuntime()` - also include runtime attributes
- `onSave(function(form, changedValues) callback)` - function which is called after the form has been saved
- `readOnly()` - creates a read-only form
- `requiredOnly()` - includes only the required attributes
- `showDeprecated()` - also include deprecated attributes
- `unsorted()` - do not sort the attributes
