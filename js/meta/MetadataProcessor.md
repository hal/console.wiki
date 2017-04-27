Reads the resource metadata using `read-resource-description` operations and stores it into the [[MetadataRegistry]].

# Methods

- `lookup((AddressTemplate|String) template, function(Metadata metadata) callback)` - Reads the metadata for the template, stores it in the registry and passes it to the callback.
