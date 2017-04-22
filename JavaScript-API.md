# JavaScript API

The goal of the JavaScript API is to open HAL for contributions written in JavaScript. These contributions could extend existing features or bring in new functionality. Therefore central classes of HAL are exported to JavaScript (see below).

# Extensions

There's no final decision yet how contributions to the console should look like. The general idea is provide specific extension points in the console: 

- Header: Add menu items to the header.
- Finder: Add new or replace existing items in a specific finder column.
- Footer: Add menu items to the footer.

Each kind of extension needs to provide different data like a name or a preview and actions in case of a finder item. For each extension point there will be an SPI which defines the concrete contract. The extension would then use the JavaScript API to interact with HAL and the management endpoint. 

# Modules

The JavaScript API is divided into several modules which define a common namespace for classes which belong together. 

## Core

The core module provides access to the core classes of HAL. The class `hal.core.Core` acts as an entrypoint which provides methods to get all relevant classes of the JavaScript API:

- `[[hal.core.Core|Core]]`
- `[hal.core.CrudOperations|CrudOperations]`

## Config

- `hal.config.AccessControlProvider`
- `hal.config.Environment`
- `hal.config.InstanceInfo`
- `hal.config.OperationMode`
- `hal.config.Role`
- `hal.config.Roles`
- `hal.config.User`
- `hal.config.Version`

## DMR

- `hal.dmr.Dispatcher`
- `hal.dmr.Composite`
- `hal.dmr.CompositeResult`
- `hal.dmr.ModelNode`
- `hal.dmr.NamedNode`
- `hal.dmr.Operation`
- `hal.dmr.OperationBuilder`
- `hal.dmr.Property`
- `hal.dmr.ResourceAddress`

## Meta

- `hal.meta.ResourceDescription`
- `hal.meta.SecurityContext`
- `hal.meta.AddressTemplate`
- `hal.meta.Metadata`
- `hal.meta.MetadataRegistry`
- `hal.meta.StatementContext`

## MBUI

TBD

## MVP

TBD

# Examples

## CRUD Operations

```js
var core = hal.core.Core.getInstance();
var statementContext = core.statementContext;
var address = "{selected.profile}/subsystem=io/worker=*";
var template = hal.meta.AddressTemplate.of(address);
var attributes = ["io-threads", "stack-size", "task-keepalive", "task-max-threads"];

core.crud.addDialog("Worker", address, attributes, function(name, address) {
   
    console.log("Worker '" + name + "' successfully added as '" + address.toString() + "'"); 
    var workerAddress = template.resolve(statementContext, name);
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

```js
var core = hal.core.Core.getInstance();

core.crud.readChildren("{selected.profile}", "subsystem", function(children) {
    for (var i = 0, len = children.length; i < len; i++) {
        console.log(children[i].name);    
    }
});
```

## Execute DMR operations

```js
var core = hal.core.Core.getInstance();
var op = core.operation("read-resource", "/").build();

core.dispatcher.execute(op, function(result) {
    console.log(result.toString()); 
});
```
