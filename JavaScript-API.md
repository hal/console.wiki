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

The module `hal.core` provides access to the core classes of HAL. The class `hal.core.Core` acts as an entrypoint to all relevant classes of the JavaScript API:

- [[hal.core.Core|Core]]
- [[hal.core.CrudOperations|CrudOperations]]

## Config

- [[hal.config.AccessControlProvider|AccessControlProvider]]
- [[hal.config.Environment|Environment]]
- [[hal.config.InstanceInfo|InstanceInfo]]
- [[hal.config.OperationMode|OperationMode]]
- [[hal.config.Role|Role]]
- [[hal.config.Roles|Roles]]
- [[hal.config.User|User]]
- [[hal.config.Version|Version]]

## DMR

- [[hal.dmr.Dispatcher|Dispatcher]]
- [[hal.dmr.Composite|Composite]]
- [[hal.dmr.CompositeResult|CompositeResult]]
- [[hal.dmr.ModelNode|ModelNode]]
- [[hal.dmr.NamedNode|NamedNode]]
- [[hal.dmr.Operation|Operation]]
- [[hal.dmr.OperationBuilder|OperationBuilder]]
- [[hal.dmr.Property|Property]]
- [[hal.dmr.ResourceAddress|ResourceAddress]]

## Meta

- [[hal.meta.ResourceDescription|ResourceDescription]]
- [[hal.meta.SecurityContext|SecurityContext]]
- [[hal.meta.AddressTemplate|AddressTemplate]]
- [[hal.meta.Metadata|Metadata]]
- [[hal.meta.MetadataRegistry|MetadataRegistry]]
- [[hal.meta.StatementContext|StatementContext]]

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
