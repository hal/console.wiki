Contains the list of standard roles plus the custom defined scoped roles.

# Properties

- `all`: [[Role]]\[\] - an array of all roles (standard and scoped)
- `standardRoles`: [[Role]]\[\] - the standard roles
- `scopedRoles`: [[Role]]\[\] - the scoped roles or an empty array if no scoped roles exist

# Methods

- `get(String id)`: [[Role]] - returns the specified role or `null` if no such role exist
