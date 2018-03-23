# HTTP
HTTP class handles HTTP methods for clients.

_This class can create GET, POST and custom requests._

<br />

## Index
**Functions:**
* [get(url)](#geturl)
* [post(url, body)](#posturl-body)
* [execute(connectionName, query)](#executeconnectionname-query)


<br />

## Functions
### get(url)
Executes a GET method and returns the response.

Variable | Description
 ------------------------- | -------------------------
url | the url to fire the GET method at

**Returns:**
a string with a response.


<br />

**Example:**
```javascript
var response = HTTP.get("https://google.com");
```

<br />

### post(url, body)
Executes a POST method and returns the response.

Variable | Description
 ------------------------- | -------------------------
url | The url to fire the POST method at
body | A body to attach to the POST method

**Returns:**
a string with a response.


<br />

**Example:**
```javascript
HTTP.post("https://google.com", {name: "newUser"}.ToString());
```

<br />

### execute(connectionName, query)
Executes a GET method with a query.

Variable | Description
 ------------------------- | -------------------------
connectionName | A connection known in the application connections
query | The query to attach to the url

**Returns:**
Returns the response, as a json object if possible.

**Exceptions:**
* _**InternalError**: Thrown if application not found in application scope._

<br />

**Example:**
```javascript
HTTP.execute("google search", "q=hello+world");
```

<br />

