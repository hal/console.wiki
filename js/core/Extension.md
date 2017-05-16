Describes an extension. Use the static factory methods to create a new extension. Call `ExtensionRegistry.register(ExtensionPoint)` to register the extension in the console. 
 
# Static Methods

- `header(String id, String title, function() entryPoint)`: [[ExtensionPoint]] - Creates a new extension which will show up as menu item in the 'Extensions' dropdown in the header.
- `footer(String id, String title, function() entryPoint)`: [[ExtensionPoint]] - Creates a new extension which will show up as menu item in the 'Extensions' dropdown in the footer.
