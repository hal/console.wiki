Registry for existing resource [[metadata|Metadata]]. If you lookup metadata using `lookup()` which was not processed yet, an exception is thrown. Either use `contains()` to check if the metadata is present or use [[MetadataProcessor]].

# Methods

- `contains((AddressTemplate|String) template)`: boolean
- `lookup((AddressTemplate|String) template)`: [[Metadata]] - returns the metadata for the given [[AddressTemplate]]. Throws an exception if there's no metadata. 
