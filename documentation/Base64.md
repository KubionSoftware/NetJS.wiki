# Base64




## Index

**functions**:
* [decode(base64)](#decodebase64)
* [encode(s)](#encodes)




## Functions
### decode(base64)
Decodes a base64 string.


Variable | Description
------------------------- | ------------------------
base64 | The string to decode

**Returns:**
Returns the decoded string.



<br>


**Example:**


```javascript
var decoded = Base64.decode("TWFuIGlzIGRpc3Rpbmd1aXNoZWQ=");
```

<br>

### encode(s)
Encodes a string as a base64 string.


Variable | Description
------------------------- | ------------------------
s | The string to encode

**Returns:**
Returns the encoded string.



<br>


**Example:**


```javascript
var encoded = Base64.encode("Man is distinguished");
```

<br>
