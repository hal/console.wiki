Template for a DMR address which might contain multiple variable parts.

An address template can be defined using the following BNF:

```
<address template> ::= "/" | <segment>
<segment>          ::= <tuple> | <segment>"/"<tuple>
<tuple>            ::= <variable> | <key>"="<value>
<variable>         ::= "{"<alpha>"}"
<key>              ::= <alpha>
<value>            ::= <variable> | <alpha> | "*"
<alpha>            ::= <upper> | <lower>
<upper>            ::= "A" | "B" | … | "Z"
<lower>            ::= "a" | "b" | … | "z"
```

Here are some examples for address templates:
```
AddressTemplate t1 = AddressTemplate.of("{selected.profile}");
AddressTemplate t2 = AddressTemplate.of("{selected.group}/jvm=*");
AddressTemplate t3 = AddressTemplate.of("{selected.host}/{selected-server}/subsystem=batch");
```

Following variables are supported:
 
- `{domain.controller}`
- `{selected.profile}`
- `{selected.group}`
- `{selected.server-config}`
- `{selected.server}`

For standalone mode the variables will resolve to an empty string. The values of the variables are managed by the [[StatementContext]]. To get a fully qualified address from an address template use the method `resolve(StatementContext, String...)`.

# Constants

- `ROOT`: [[AddressTemplate]] - the root address

# Static Methods

- `of(String address)`: [[AddressTemplate]]

# Properties

- `empty`: boolean
- `firstKey`: String
- `firstValue`: String
- `lastKey`: String
- `lastValue`: String
- `parent`: [[AddressTemplate]] - the parent of this template. Returns `AddressTemplate.of("/")`, if this is already the root template.
- `size`: int
- `template`: String

# Methods

- `append(String|AddressTemplate template)`
- `resolve(StatementContext context, String... wildcards)`: [[ResourceAddress]] - resolves this address template against the specified statement context using an optional list of values for wildcards in the template. The wildcards are replaced from left to right.
- `toString()`: String
