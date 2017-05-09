A builder to create new [[tables|Table]]. Use the builder to add buttons and columns to the table. 

Use the methods in [[Core]] to get a [[TableBuilder]]: 

```js
var core = hal.core.Core.getInstance();
var table = core.table("/path=*")
    .add(name, "/path=*", ["name", "path", "relative-to"], refresh)
    .remove(name, "/path=*", t => t.selectedRow.get("name").asString(), refresh)
    .columns(["name", "path"])
    .build();
```

# Methods

- `add(String type, (AddressTemplate|String) address, String[] attributes, function(String name, ResourceAddress address) callback)`
 
  Adds a button to add a new resource using an add-resource dialog.
   
  - `type`: String - the human readable resource type used in the dialog header and success message
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|String) - the address for the add operation. Must end in `<resource type>=*`.
  - `attributes`: String\[\] - additional attributes (besides the required attributes) which should be part of the add-resource dialog. May be `null` or empty.
  - `callback`: function(String name, [[ResourceAddress]] address) - the callback executed after the resource has been added 

- `remove(String type, (AddressTemplate|String) address, function(Table table) name, function(Table table) callback)`

  Adds a button to remove the selected resource. 
  
  - `type`: String - the human readable resource type used in the confirmation dialog and success message
  - `address`: ([[AddressTemplate]]|[[ResourceAddress]]|String) - the base address for the remove operation. Must end in `<resource type>=*`.
  - `name`: function([[Table]] table) - a function which must return the name of the selected resource. The name is used to build the fully qualified address. Usually something like `table => table.selectedRow.name` (if the table uses a [[NamedNode]]).
  - `callback`: function() - the callback executed after the resource has been removed

- `build()` - builds and returns the table
- `button(String text, String scope, function(Table table) handler)`

  Adds a custom button which triggers the specified handler. 
  
  - `text`: String - the text on the button
  - `scope`: String - use `selected` if the button should be enabled if one or more rows are selected. Use `selectedSingleSince` if the button should be enabled if there's a single row selected. Use `null` if the button should be always enabled. 
  - `handler`: function([[Table]] table) - the button handler
    
- `column(String attribute)` - Adds a single column to the table 
- `columns(String[] attribute)` - Adds multiple columns to the table 
