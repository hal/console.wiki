Registry for resource metadata. 

# Methods

- `contains((AddressTemplate|String) template)`: boolean
- `lookup((AddressTemplate|String) template)`: [[Metadata]] - returns the metadata for the given [[AddressTemplate]]. Throws an exception if there's no metadata. 
