Represents the result of a composite operation.

# Properties

- `empty`: boolean
- `steps`: [[ModelNode]]\[\] - the steps (0-based!)
- `size`: int

# Methods

- `step(String step)`: [[ModelNode]] - returns the specified step. Steps are 1-based and have the format "step-\<index\>".
