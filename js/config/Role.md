Class representing a standard or scoped role.

# Nested Types

- `hal.config.Role.Type`

Enum about the role type. Can be either `STANDARD`, `HOST` or `SERVER_GROUP`

# Constants

- `ADMINISTRATOR`
- `AUDITOR`
- `DEPLOYER`
- `MAINTAINER`
- `MONITOR`
- `OPERATOR`
- `SUPER_USER`

# Properties

- `baseRole`: [[Role]]
- `id`: string
- `name`: string
- `scope`: string[]
- `scoped`: boolean
- `standard`: boolean 
- `type`: hal.config.Role.Type

# Methods

- `toString()`
