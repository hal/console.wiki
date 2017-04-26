A form to view and modify resources of a specific type. The form uses well defined states and operations. It contains a list of form items which are used to view and modify the attributes of the model. The form modifies the model in memory only. It does not execute DMR operations. Use the method `onSave()` in [[FormBuilder]] to persist the changes in the management model.

Use the methods in [[Core]] to get a [[FormBuilder]] and build forms:

```js
var core = hal.core.Core.getInstance();
var form = core.form("{selected.profile}/subsystem=request-controller")
    .onSave(function(f, changedValues) {
        // use CrudOperations to persist the changes
    })
    .build();
document.getElementById("form-container").appendChild(form.element);
form.attach(); 
```

# Properties

- `element`: Element - the DOM element of the form
- `model`: [[ModelNode]]|[[NamedNode]] - the model of the form
- `transient`: boolean - `true` if the form is used only to add new models or if the model is undefined
- `undefined`: boolean - `true` if the model is `null` or undefined

# Methods

- `attach()` - Call this method **after** the form has been added to the DOM. It registers internal event handlers and takes care of the Bootstrap and PatternFly initialization.
- `cancel()` - Cancels any modifications and leaves the edit mode.
- `clear()` - Clears the form by removing the model reference and by clearing all form fields.
- `edit((ModelNode|NamedNode) model)` - Populates the editing state with the values from the model.
- `save()` - Validates the form and its fields and upon successful validation persists the changes to the model. Calls the save callback.
- `view((ModelNode|NamedNode) model)` - Updates the read-only state with the values from the model.
