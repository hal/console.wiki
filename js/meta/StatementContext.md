Contains global state. 

# Properties

- `domainController`: String - Please not that this might not always resolve to the domain controller. For some edge cases (e.g. when the current user is assigned to a host scoped role which is scoped to a slave host), this resolves to the first host which was read during bootstrap. In any case it is resolved to an existing host.
- `selected.profile`: String
- `selected.host`: String
- `selected.server-config`: String
- `selected.server`: String

In standalone the properties are `null`.
