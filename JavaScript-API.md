The goal of the JavaScript API is to open HAL for JavaScript developers. The API can be used to write extensions which add features to the console. Another use case is to write small applications which interact with the management interface. A monitoring tool which shows the statistics of all data-source pools across the domain could be an example of such an application.

# Modules

The JavaScript API is divided into several modules which define a common namespace for classes which belong together. 

## Core

The module `hal.core` provides access to the core classes of HAL. The class `hal.core.Core` acts as an entrypoint to all relevant parts of the JavaScript API:

- [[hal.core.Core|Core]]
- [[hal.core.CrudOperations|CrudOperations]]
- [[hal.core.ExtensionPoint|ExtensionPoint]]
- [[hal.core.ExtensionRegistry|ExtensionRegistry]]

## Config

The module `hal.config` contains classes which hold information about the console and its environment. 

- [[hal.config.AccessControlProvider|AccessControlProvider]]
- [[hal.config.Endpoints|Endpoints]]
- [[hal.config.Environment|Environment]]
- [[hal.config.InstanceInfo|InstanceInfo]]
- [[hal.config.OperationMode|OperationMode]]
- [[hal.config.Role|Role]]
- [[hal.config.Roles|Roles]]
- [[hal.config.User|User]]
- [[hal.config.Version|Version]]

## Meta

The module `hal.meta` provides access to the metadata of resources.

- [[hal.meta.ResourceDescription|ResourceDescription]]
- [[hal.meta.SecurityContext|SecurityContext]]
- [[hal.meta.AddressTemplate|AddressTemplate]]
- [[hal.meta.Metadata|Metadata]]
- [[hal.meta.MetadataProcessor|MetadataProcessor]]
- [[hal.meta.MetadataRegistry|MetadataRegistry]]
- [[hal.meta.StatementContext|StatementContext]]

## DMR

The module `hal.dmr` deals with executing operations and the DMR API.

- [[hal.dmr.Dispatcher|Dispatcher]]
- [[hal.dmr.Composite|Composite]]
- [[hal.dmr.CompositeResult|CompositeResult]]
- [[hal.dmr.ModelNode|ModelNode]]
- [[hal.dmr.ModelNodeHelper|ModelNodeHelper]]
- [[hal.dmr.NamedNode|NamedNode]]
- [[hal.dmr.Operation|Operation]]
- [[hal.dmr.OperationBuilder|OperationBuilder]]
- [[hal.dmr.Property|Property]]
- [[hal.dmr.ResourceAddress|ResourceAddress]]

## UI

The module `hal.ui` contains classes to build the user interface.

- [[hal.ui.Form|Form]]
- [[hal.ui.FormBuilder|FormBuilder]]
- [[hal.ui.Table|Table]]
- [[hal.ui.TableBuilder|TableBuilder]]

## MVP

The module `hal.mvp` provides access to the model view presenter framework which is used in HAL.

TBD

# Examples

See [[Examples]] to see the JavaScript API in action.
