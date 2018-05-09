# Session
Sessions are implemented using ASP.NET. You can use the session to store and retrieve values.
_This class can set, get and remove key-value pairs._
_Unlike SessionStorage in browsers, this session allows you to store all types of variables instread of only strings._
<br>


## Index

**functions**:
* [get(key)](#getkey)
* [set(key,value)](#setkeyvalue)
* [remove(key)](#removekey)
* [clear()](#clear)
* [getAll()](#getall)

**examples**:
* [Functions implementation](#Functions-implementation)
<br>



## Functions
### get(key)
Sessions.get takes a key, gets the value linked in the session and returns the value.


Variable | Description
------------------------- | ------------------------
key | The key to get a value from

**Returns:**
Value linked to key.

**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>


**Example:**


```javascript
var value = Sessions.get("userID");
```

<br>

### set(key,value)
Sessions.set takes a key and a value and sets the link in the session.


Variable | Description
------------------------- | ------------------------
key | The key to set a value with
value | The value to link to the key


**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>


**Example:**


```javascript
Session.set("userId", user.id);
```

<br>

### remove(key)
Sessions.remove takes a key and removes it from the session.


Variable | Description
------------------------- | ------------------------
key | The key to get a value from


**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>


**Example:**


```javascript
Sessions.remove("userId");
```

<br>

### clear()
Sessions.clear removes all values from the session.


**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>


**Example:**


```javascript
Sessions.clear();
```

<br>

### getAll()
Sessions.getAll returns the entire session object.

**Returns:**
Object containing all keys and values.

**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>


**Example:**


```javascript
var session = Sessions.getAll();
```

<br>

## Examples
### Functions implementation
Here you can see the functions of this class in action:

```javascript
Sessions.set("key", "value");
console.log(Sessions.get("key"); //prints: value
Sessions.delete("key");
```


<br>

