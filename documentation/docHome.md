# DocHome
## [[Functions | Functions]]
Functions class contain functions that are injected directly into the engine.

**Functions**:
* [[include(file, variables) | Functions#includefile-variables]]
* [[import(file) | Functions#importfile]]
* [[redirect(url) | Functions#redirecturl]]

## [[XDoc | XDoc]]
A Compatibility class for XDoc, to ensure possibility of usage of XDoc with NetJS.

**Functions**:
* [[include(name, parameters) | XDoc#includename-parameters]]
* [[get(key, context, id) | XDoc#getkey-context-id]]

## [[SQL | SQL]]
SQL class contains basic methods for communicating with SQL databases configured in the config.

**Functions**:
* [[get(connectionName, table) | SQL#getconnectionName-table]]
* [[set(connectionName, table, id, info) | SQL#setconnectionName-table-id-info]]
* [[insert(connectionName, table, info) | SQL#insertconnectionName-table-info]]
* [[execute(connectionName, query) | SQL#executeconnectionName-query]]

**[[Examples | SQL#Examples]]**:
* [[Query's | SQL#Query's]]

## [[HTTP | HTTP]]
HTTP class handles HTTP methods for clients.

**Functions**:
* [[get(url) | HTTP#geturl]]
* [[post(url, body) | HTTP#posturl-body]]
* [[execute(connectionName, query) | HTTP#executeconnectionName-query]]

## [[IO | IO]]
IO class contains methods for file manipulation.

**Functions**:
* [[write(file, content) | IO#writefile-content]]
* [[read(file) | IO#readfile]]
* [[delete(file) | IO#deletefile]]

**[[Examples | IO#Examples]]**
## [[Log | Log]]
Log class contains methods for logging to a file.

**Functions**:
* [[write(log) | Log#writelog]]

## [[Session | Session]]
Sessions are implemented using ASP.NET. You can use the session to store and retrieve values.

**Functions**:
* [[get(key) | Session#getkey]]
* [[set(key, value) | Session#setkey-value]]
* [[delete(key) | Session#deletekey]]

**[[Examples | Session#Examples]]**:
* [[Functions implementation | Session#Functions-implementation]]

