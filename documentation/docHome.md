# DocHome
## [[Functions | Functions]]
Functions class contain functions that are injected directly into the engine.

**Functions**:
* [[include(file, variables) | Functions#include(file,-variables)]]
* [[import(file) | Functions#import(file)]]
* [[redirect(url) | Functions#redirect(url)]]

## [[XDoc | XDoc]]
A Compatibility class for XDoc, to ensure possibility of usage of XDoc with NetJS.

**Functions**:
* [[include(name, parameters) | XDoc#include(name,-parameters)]]
* [[get(key, context, id) | XDoc#get(key,-context,-id)]]

## [[SQL | SQL]]
SQL class contains basic methods for communicating with SQL databases configured in the config.

**Functions**:
* [[get(connectionName, table) | SQL#get(connectionName,-table)]]
* [[set(connectionName, table, id, info) | SQL#set(connectionName,-table,-id,-info)]]
* [[insert(connectionName, table, info) | SQL#insert(connectionName,-table,-info)]]
* [[execute(connectionName, query) | SQL#execute(connectionName,-query)]]

**[[Examples | SQL#Examples]]**:
* [[Query's | SQL#Query's]]

## [[HTTP | HTTP]]
HTTP class handles HTTP methods for clients.

**Functions**:
* [[get(url) | HTTP#get(url)]]
* [[post(url, body) | HTTP#post(url,-body)]]
* [[execute(connectionName, query) | HTTP#execute(connectionName,-query)]]

## [[IO | IO]]
IO class contains methods for file manipulation.

**Functions**:
* [[write(file, content) | IO#write(file,-content)]]
* [[read(file) | IO#read(file)]]
* [[delete(file) | IO#delete(file)]]

**[[Examples | IO#Examples]]**
## [[Log | Log]]
Log class contains methods for logging to a file.

**Functions**:
* [[write(log) | Log#write(log)]]

## [[Session | Session]]
Sessions are implemented using ASP.NET. You can use the session to store and retrieve values.

**Functions**:
* [[get(key) | Session#get(key)]]
* [[set(key, value) | Session#set(key,-value)]]
* [[delete(key) | Session#delete(key)]]

**[[Examples | Session#Examples]]**:
* [[Functions implementation | Session#Functions-implementation]]

