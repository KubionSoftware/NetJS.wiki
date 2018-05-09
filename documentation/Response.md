# Response




## Index

**functions**:
* [setCookie(name,value,options)](#setcookienamevalueoptions)
* [removeCookie(name)](#removecookiename)
* [setHeader(name,value)](#setheadernamevalue)
* [removeHeader(name)](#removeheadername)
* [sendBytes(bytes)](#sendbytesbytes)
* [sendFile(name)](#sendfilename)
* [setStatusCode(statusCode)](#setstatuscodestatuscode)
* [setStatusDescription(statusDescription)](#setstatusdescriptionstatusdescription)
* [setEncoding(encoding)](#setencodingencoding)




## Functions
### setCookie(name,value,options)
Writes a cookie.


Variable | Description
------------------------- | ------------------------
name | The name of the cookie (string)
value | The value to set (string)
options | Options: expires (date), path (string) and httpOnly (boolean)




<br>


**Example:**


```javascript
Response.setCookie("SSID", "AE3oaD8COGojttJue", {
    expires: new Date(),
    path: "localhost/example",
    httpOnly: false
});
```

<br>

### removeCookie(name)
Removes a cookie.


Variable | Description
------------------------- | ------------------------
name | The name of the cookie (string)




<br>


**Example:**


```javascript
Response.removeCookie("SSID")
```

<br>

### setHeader(name,value)
Writes an header.


Variable | Description
------------------------- | ------------------------
name | The name of the header (string)
value | The value to set (string)




<br>


**Example:**


```javascript
Response.setHeader("Content-Type", "application/json");
```

<br>

### removeHeader(name)
Removes an header.


Variable | Description
------------------------- | ------------------------
name | The name of the header (string)




<br>


**Example:**


```javascript
Response.removeHeader("ApplicationID")
```

<br>

### sendBytes(bytes)
Sends an array of bytes and exits the execution immediately


Variable | Description
------------------------- | ------------------------
bytes | The bytes to send (Uint8Array)




<br>


**Example:**


```javascript
Request.sendBytes(bytes);
```

<br>

### sendFile(name)
Sends an file and exits the execution immediately


Variable | Description
------------------------- | ------------------------
name | The name of the file (string)




<br>


**Example:**


```javascript
Request.sendFile("image.png");
```

<br>

### setStatusCode(statusCode)
Sets the response status code.


Variable | Description
------------------------- | ------------------------
statusCode | The status code (number)




<br>


**Example:**


```javascript
Response.setStatusCode(200);
```

<br>

### setStatusDescription(statusDescription)
Sets the response status description.


Variable | Description
------------------------- | ------------------------
statusDescription | The status description (number)




<br>


**Example:**


```javascript
Response.setStatusDescription(200);
```

<br>

### setEncoding(encoding)
Sets the response encoding.


Variable | Description
------------------------- | ------------------------
encoding | The web name (registered with IANA) of the encoding (string)




<br>


**Example:**


```javascript
Response.setEncoding("UTF-8");
```

<br>
