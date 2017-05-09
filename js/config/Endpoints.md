Contains absolute URLs to the different management endpoints. You'll need this class if you develop an extension which is served from a different origin. In that case use the method `useBase(String managementEndpoint)` to initialize the management endpoint. By default the endpoint is set to `http://localhost:9990`. 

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