# Request




## Index

**functions**:
* [getCookie(name)](#getcookiename)
* [getCookies()](#getcookies)
* [getHeader(name)](#getheadername)
* [getHeaders()](#getheaders)
* [getUrl()](#geturl)
* [getPath()](#getpath)
* [getParameter(name)](#getparametername)
* [getParameters()](#getparameters)
* [getContent()](#getcontent)
* [getEncoding()](#getencoding)
* [getMethod()](#getmethod)
* [isSecure()](#issecure)
* [getForm()](#getform)
* [getSessionId()](#getsessionid)
* [getUser()](#getuser)
* [getFileCount()](#getfilecount)
* [getFile(index)](#getfileindex)
* [saveFile(index,name)](#savefileindexname)




## Functions
### getCookie(name)
Reads a cookie.


Variable | Description
------------------------- | ------------------------
name | The name of the cookie (string)

**Returns:**
The cookie value (string)



<br>


**Example:**


```javascript
var ssid = Request.getCookie("SSID");
```

<br>

### getCookies()
Reads all cookies.

**Returns:**
An object with the keys being the cookie names and the values the cookie values



<br>


**Example:**


```javascript
var cookies = Response.getCookies();
```

<br>

### getHeader(name)
Reads a request header.


Variable | Description
------------------------- | ------------------------
name | The name of the header (string)

**Returns:**
The header value (string)



<br>


**Example:**


```javascript
var acceptedTypes = Request.getHeader("Accept");
```

<br>

### getHeaders()
Reads all headers.

**Returns:**
An object with the keys being the header names and the values the header values



<br>


**Example:**


```javascript
var headers = Request.getHeaders();
```

<br>

### getUrl()
Gets the requested URL

**Returns:**
The url (string)



<br>


**Example:**


```javascript
var url = Request.getUrl();
```

<br>

### getPath()
Gets the requested path

**Returns:**
The path (string[])



<br>


**Example:**


```javascript
var path = Request.getPath();
```

<br>

### getParameter(name)
Gets a parameter from the query part of the url


Variable | Description
------------------------- | ------------------------
name | The name of the parameter (string)

**Returns:**
The value (string)



<br>


**Example:**


```javascript
var value = Request.getParameter("q");
```

<br>

### getParameters()
Gets all parameters from the query part of the url

**Returns:**
An object with the keys being the parameter names and the values being the parameter values (string)



<br>


**Example:**


```javascript
var parameters = Request.getParameters();
```

<br>

### getContent()
Gets the content of the request

**Returns:**
The content (string)



<br>


**Example:**


```javascript
var content = Request.getContent();
```

<br>

### getEncoding()
Gets the encoding of the request content

**Returns:**
The web name (registered with IANA) of the encoding (string)



<br>


**Example:**


```javascript
var encoding = Request.getEncoding();
```

<br>

### getMethod()
Gets the method of the request

**Returns:**
The method (string)



<br>


**Example:**


```javascript
var method = Request.getMethod();
```

<br>

### isSecure()
Checks if the request is secure (via HTTPS)

**Returns:**
If the request is secure (boolean)



<br>


**Example:**


```javascript
var secure = Request.isSecure();
```

<br>

### getForm()
Gets the form content of the request

**Returns:**
An object with the keys being the field names and the values being the field values



<br>


**Example:**


```javascript
var form = Request.getForm();
```

<br>

### getSessionId()
Gets the sessionId from IIS

**Returns:**
The session id, a unique string for each different session



<br>


**Example:**


```javascript
var sessionId = Request.getSessionId();
```

<br>

### getUser()
Gets information about the user IP and agent

**Returns:**
An object with {
                ip: "192.0.168.2",
                agent: "Mozilla/5.0 (iPad; U; CPU OS 3_2_1 like Mac OS X; en-us) ..."
            }



<br>


**Example:**


```javascript
var user = Request.getUser();
```

<br>

### getFileCount()
Gets the number of files in the request

**Returns:**
The file count (number)



<br>


**Example:**


```javascript
var fileCount = Request.getFileCount();
```

<br>

### getFile(index)
Gets a file from the request


Variable | Description
------------------------- | ------------------------
index | The index of the file (number)

**Returns:**
An object with: {
                content: [[Uint8Array]],
                contentType: "image/png",
                size: 35937, // bytes,
                name: "image.png"
            }



<br>


**Example:**


```javascript
var file = Request.getFile(0);
```

<br>

### saveFile(index,name)
Saves a file to disk


Variable | Description
------------------------- | ------------------------
index | The index of the file (number)
name | The name of the new file (string)




<br>


**Example:**


```javascript
Request.saveFile(0, "image.png");
```

<br>
