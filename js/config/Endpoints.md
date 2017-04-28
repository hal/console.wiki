Contains absolute URLs for the different management endpoints. You'll need this class if you develop an extension using a different origin. In that case use the method `useBase(String managementEndpoint)` to set the management endpoint. Usuually this is something like `http://localhost:9990`. 

Finally don't forget to add *your* origin as allowed origin in the configuration:

```
/core-service=management/management-interface=http-interface:list-add(name=allowed-origins,value=<your origin>)
reload
```

# Properties

- `dmr`: String - the URL for the management endpoint to execute DMR operations 
- `upload`: String - the URL for the management endpoint to upload content
- `sameOrigin`: boolean - whether the management endpoint and the executing code have the same origin

# Methods

- `useBase(String managementEndpoint)` - changes the management endpoint