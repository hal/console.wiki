Reads resource [[metadata|Metadata]] using `read-resource-description` operations and stores it into the [[MetadataRegistry]]. If you're sure the metadata is present you can use [[MetadataRegistry]] instead.

# Methods

- `lookup((AddressTemplate|String) template, function(Metadata metadata) callback)` - Reads the metadata for the template, stores it in the registry and passes it to the callback. If the metadata is already in the registry it's passed directly to the callback. 
