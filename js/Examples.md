The following sections contains some basic examples how to use the JavaScript API.

## CRUD Operations

This example shows the CRUD operations in action. First a IO worker is created using an add-resource dialog, then the newly created resource is read. Finally the IO worker is modified and removed again. 

```js
var core = hal.core.Core.getInstance();
var address = "{selected.profile}/subsystem=io/worker=*";
var template = hal.meta.AddressTemplate.of(address);
var attributes = ["io-threads", "stack-size", "task-keepalive", "task-max-threads"];

core.crud.addDialog("Worker", address, attributes, function(name, address) {
   
    console.log("Worker '" + name + "' successfully added as '" + address.toString() + "'"); 
    var workerAddress = template.resolve(core.statementContext, name);
    core.crud.read(workerAddress, function(worker) {
        
        console.log(worker.toString());
        core.crud.save("Worker", name, template, {"stack-size": 42}, function() {
            
            console.log("Worker '" + name + "' successfully modified"); 
            core.crud.remove("Worker", name, workerAddress, function() {
                
                console.log("Worker '" + name + "' successfully removed"); 
            });
        });
    });
});
```

## Read Child Resources

This example uses the crud operations to read the children of a resource. In this case the subsystems of the selected profile are read. 

```js
var core = hal.core.Core.getInstance();

core.crud.readChildren("{selected.profile}", "subsystem", function(children) {
    for (var i = 0, len = children.length; i < len; i++) {
        console.log(children[i].name);    
    }
});
```

## Execute DMR operations

This example shows how to execute arbitrary operations. 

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

## UI Elements

### Form

Creates a form to view and edit the transaction manager defined at `/subsystem=transactions`. Make sure to load the transactions metadata before running this example.

```js
var name = "Transaction Manager";
var core = hal.core.Core.getInstance();
var template = hal.meta.AddressTemplate.of("{selected.profile}/subsystem=transactions");
var metadata = core.metadataRegistry.lookup(template);

var form = core.form(metadata)
    .onSave(function(f, changedValues) {
        core.crud.saveSingleton(name, template, changedValues, refresh);
    })
    .build();

$("#hal-root-container")
    .empty()
    .append("<h1>" + name + "</h1>")
    .append("<p>" + metadata.description.description + "</p>")
    .append(form.element);
form.attach();
refresh();

function refresh() {
    core.crud.read(template, function(config) { form.view(config); });
}
```

### Table

Creates a table to manage paths defined at `/path=*`. Make sure to load the path metadata before running this example.

```js
var name = "Path";
var core = hal.core.Core.getInstance();
var template = hal.meta.AddressTemplate.of("/path=*");
var metadata = core.metadataRegistry.lookup(template);

var table = core.table(metadata)
    .add(name, template, ["name", "path", "relative-to"], function(name, address) { refresh() })
    .remove(name, template, function(table) { return table.selectedRow.get("name").asString(); }, refresh)
    .columns(["name", "path"])
    .build();

$("#hal-root-container")
    .empty()
    .append("<h1>" + name + "</h1>")
    .append("<p>" + metadata.description.description + "</p>")
    .append(table.element);
table.attach();
refresh();

function refresh() {
    core.crud.readChildren("/", "path", function(properties) {
        table.update(properties.map(function(property) {
            return property.value;     
        }));
    });
}
```

### Master Detail

Creates a master-detail view to manage log categories defined at `{selected.profile}/subsystem=logging/logger=*`. Make sure to load the logger metadata before running this example.

```js
var type = "Category";
var core = hal.core.Core.getInstance();
var template = hal.meta.AddressTemplate.of("{selected.profile}/subsystem=logging/logger=*");
var metadata = core.metadataRegistry.lookup(template);

var table = core.table(metadata)
    .add(type, template, ["level", "handlers", "use-parent-handlers"], refresh)
    .remove(type, template, currentCategory, refresh)
    .columns(["category", "level"])
    .build();

var form = core.form(metadata)
    .onSave(function(f, changedValues) {
        core.crud.save(type, f.model.get("category").asString(), template, changedValues, refresh);
    })
    .build();

$("#hal-root-container")
    .empty()
    .append("<h1>Categories</h1>")
    .append("<p>" + metadata.description.description + "</p>")
    .append(table.element)
    .append(form.element);

table.attach();
form.attach();
table.bindForm(form);
refresh();

function currentCategory(table) {
    return table.selectedRow.get("category").asString();
}

function refresh() {
    core.crud.readChildren(template.parent, "logger", function(logger) {
        table.update(logger.map(function(property) {
            return property.value;     
        }));
    });
}
```
