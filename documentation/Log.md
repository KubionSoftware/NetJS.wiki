# Log
Log class contains methods for logging to a file.


<br />

## Index
**Functions:**
* [write(log)](#writelog)


<br />

## Functions
### write(log)
Writes a log to the system configured log.

Variable | Description
 ------------------------- | -------------------------
log | The log that needs to be written

**Exceptions:**
* _**InternalError**: Thrown when there is no application in the application scope._

<br />

**Example:**
```javascript
Log.write("Hello world!");
```

<br />

