Represents the RBAC related payload from the `read-resource-description` operation.

# Constants

- `READ_ONLY`: [[SecurityContext]] - a security context which always returns `false`.
- `RWX`: [[SecurityContext]] - a security context which always returns `true`.

# Properties

- `readable`: boolean
- `writable`: boolean

# Methods

- `isReadable(String attribute)`: boolean
- `isWritable(String attribute)`: boolean
- `isExecutable(String operation)`: boolean
