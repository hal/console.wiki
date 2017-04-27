Represents a fully qualified DMR address ready to be put into a DMR [[operation|Operation]]. 

# Base Class

- [[ModelNode]]

# Properties

- `empty`: boolean
- `firstValue`: String
- `lastName`: String
- `lastValue`: String
- `parent`: [[ResourceAddress]] - the parent of this address. Returns `this`, if this is already the root address. 
- `size`: int

# Static Methods

- `root()`: [[ResourceAddress]] - creates an empty resource address.

# Methods

- `addAddress(ResourceAddress address)`
- `addSegment(String name, String value)`
- `replaceValue(String name, String value)`
- `toString()`: String
