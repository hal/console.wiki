Registry for metadata of resources. Metadata is added internally as you use the different features of the console. If you open the configurations screens to change the logging subsystem, the related metadata is read once and stored in the registry. 
 
# Methods

- `contains((String|AddressTemplate) template)`: boolean
- `lookup((String|AddressTemplate) template)`: [[Metadata]] - returns the metadata for the given [[AddressTemplate]]. Throws an exception if there's no metadata. 
