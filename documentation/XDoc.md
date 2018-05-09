# XDoc
A Compatibility class for XDoc, to ensure possibility of usage of XDoc with NetJS.



## Index

**functions**:
* [include(name,parameters)](#includenameparameters)
* [load(name,parameters)](#loadnameparameters)
* [get(key,context,id)](#getkeycontextid)
* [set(key,context,id,value)](#setkeycontextidvalue)




## Functions
### include(name,parameters)
XDoc.include includes an XDoc template and writes the result to the buffer


Variable | Description
------------------------- | ------------------------
name | Name of the included file
parameters | optional, 0 or more parameters to be set before executing the template

**Returns:**
Undefined

**Exceptions**:
* _**InternalError**: Thrown when no application has been found in the application scope._


<br>


### load(name,parameters)
XDoc.load includes an XDoc template and returns the result.


Variable | Description
------------------------- | ------------------------
name | Name of the included file
parameters | optional, 0 or more parameters to be set before executing the template

**Returns:**
The result of executing the file.

**Exceptions**:
* _**InternalError**: Thrown when no application has been found in the application scope._


<br>


### get(key,context,id)
XDoc.get gets a value from the XDoc session


Variable | Description
------------------------- | ------------------------
key | Value name
context | Context name
id | ID name

**Returns:**
The session value as a string

**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>


### set(key,context,id,value)
XDoc.set sets a value in the XDoc session


Variable | Description
------------------------- | ------------------------
key | Value name
context | Context name
id | ID name
value | The value to set, is converted to a string

**Returns:**
Undefined

**Exceptions**:
* _**InternalError**: Thrown when no application has been found in application scope._


<br>

