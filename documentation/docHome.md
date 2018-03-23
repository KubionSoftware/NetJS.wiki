# DocHome
## [[Functions | Functions]]
Functions class contain functions that are injected directly into the engine.

**Functions**:
* [[include(file, variables) | Functions#includefile-variables]]
* [[import(file) | Functions#importfile]]
* [[redirect(url) | Functions#redirecturl]]


<br />

## [[XDoc | XDoc]]
A Compatibility class for XDoc, to ensure possibility of usage of XDoc with NetJS.

**Functions**:
* [[include(name, parameters) | XDoc#includename-parameters]]
* [[get(key, context, id) | XDoc#getkey-context-id]]


<br />

## [[SQL | SQL]]
SQL class contains basic methods for communicating with SQL databases configured in the config.

**Functions**:
* [[get(connectionName, table) | SQL#getconnectionname-table]]
* [[set(connectionName, table, id, info) | SQL#setconnectionname-table-id-info]]
* [[insert(connectionName, table, info) | SQL#insertconnectionname-table-info]]
* [[execute(connectionName, query) | SQL#executeconnectionname-query]]

**Examples**:
* [[Query's | SQL#querys]]


<br />

## [[HTTP | HTTP]]
HTTP class handles HTTP methods for clients.

**Functions**:
* [[get(url) | HTTP#geturl]]
* [[post(url, body) | HTTP#posturl-body]]
* [[execute(connectionName, query) | HTTP#executeconnectionname-query]]


<br />

## [[IO | IO]]
IO class contains methods for file manipulation.

**Functions**:
* [[write(file, content) | IO#writefile-content]]
* [[read(file) | IO#readfile]]
* [[delete(file) | IO#deletefile]]

**[[Examples | IO#examples]]**


<br />

## [[Log | Log]]
Log class contains methods for logging to a file.

**Functions**:
* [[write(log) | Log#writelog]]


<br />

## [[Session | Session]]
Sessions are implemented using ASP.NET. You can use the session to store and retrieve values.

**Functions**:
* [[get(key) | Session#getkey]]
* [[set(key, value) | Session#setkey-value]]
* [[delete(key) | Session#deletekey]]

**Examples**:
* [[Functions implementation | Session#functions-implementation]]


<br />

