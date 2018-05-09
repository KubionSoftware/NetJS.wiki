# HTTP
Sends HTTP requests.



## Index

**functions**:
* [execute(connectionName,query,options)](#executeconnectionnamequeryoptions)




## Functions
### execute(connectionName,query,options)
Executes a HTTP request.


Variable | Description
------------------------- | ------------------------
connectionName | A connection from the connections.json
query | The query to attach to the url
options | Optional settings: method (string), content (string), cookies (object), headers (object)

**Returns:**
Returns the response, as a json object if response Content-Type is 'application/json'.

**Exceptions**:
* _**Error**: Thrown if the request failed_


<br>


**Example:**


```javascript
var result = HTTP.execute("REST", "articles", {
    method: "POST",
    content: JSON.stringify(article),
    cookies: {
        UserID: "23433"
    },
    headers: {
        ApplicationID: "NetJS"
    }
});
```

<br>
