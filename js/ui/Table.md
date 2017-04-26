A table to add, list and remove resources of a specific type. 

Use the methods in [[Core]] to get a [[TableBuilder]] and build forms:

```js
var core = hal.core.Core.getInstance();
var table = core.table("/path=*")
    .add(name, "/path=*", ["name", "path", "relative-to"], refresh)
    .remove(name, "/path=*", function(t) { return t.selectedRow.get("name").asString(); }, refresh)
    .columns(["name", "path"])
    .build();
document.getElementById("table-container").appendChild(table.element);
table.attach(); 
```

# Properties

- `element`: Element - the DOM element of the table
- `selectedRow`: [[ModelNode]]\[\]|[[NamedNode]]\[\] - the selected rows or an empty array if there's no selection
- `selectedRows`: [[ModelNode]]|[[NamedNode]] - the selected row or `null` if there's no selection
- `rows`: [[ModelNode]]\[\]|[[NamedNode]]\[\] - the rows of the table

# Methods

- `attach()` - Call this method **after** the table has been added to the DOM. It registers internal event handlers and takes care of the Bootstrap and PatternFly initialization.
- `bindForm(Form form)` - Binds the form to the table. If a row in the table is selected the specified form is populated. Call this method **after** `attach()`.
- `bindForms(Form form)` - Binds the forms to the table. If a row in the table is selected the specified forms are populated. Call this method **after** `attach()`.
- `clear()` - removes all rows from the table
- `enableButton(int index, boolean enable)` - enables / disables a button
- `onSelectionChange(function(Table table) handler)` - Registers a handler if the selection changes. That is when a row is selected *or* deselected.
- `update((ModelNode[]|NamedNode[]) data)` - updates the rows
