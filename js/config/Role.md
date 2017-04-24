Represents a standard or scoped role.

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
- `id`: String
- `name`: String
- `scope`: String[]
- `scoped`: boolean
- `standard`: boolean 
- `type`: hal.config.Role.Type

# Methods

- `toString()`
