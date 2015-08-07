#FileDB

##Constructor Details
`- (void) constructor(api_key)`

The main object that bundles all API calls and handle asynchronous communication with Dropbox

**Parameters:**
* **api_key** (String) -- An Dropbox API-Key to authenticate against Dropbox. The key has to be valid for Dropboxs' Core API

##Instance Method Details
`- (void) setupDropbox(callback)`

This Method initializes all connections with the dropbox servers am loads all data into the local cache for later queries. 

**Parameters:**
* **callback** (function( )) -- Is called after all data has finished loading. Before this callback has not been called, no queries will return any data, since there is no data present in the tables at that time. 


***
`- (Array<Object>) query(table_name,params)`

**Parameters:**
* **table_name** (String) -- The name of the table that should be selected from
* **params** (Object or function(Object)) -- Either a function `(Boolean) function(Object)` that determines whether the passed object should be returned, or an Object hat specifies all values that should be returned . `{name:John}` would return all Objects with the attribute "name" equal to "John"