# Functions
Functions class contain functions that are injected directly into the engine.


<br />

## Index
**Functions:**
* [include(file, variables)](#includefile-variables)
* [import(file)](#importfile)
* [redirect(url)](#redirecturl)


<br />

## Functions
### include(file, variables)
includetakes a file, runs the code in the file and returns the value.
If an object is given as second parameter, those variables will be set in the code before execution.
Default filetype is ".js".

Variable | Description
 ------------------------- | -------------------------
file | The file to include
variables | An object with variables to setup the file before execution

**Exceptions:**
* _**InternalError**: Thrown when no application is found in application scope._

<br />

**Example:**
```javascript
include("renderLayout.js", {loggedIn: true});
```

<br />

### import(file)
import takes a file and runs the code in the file with the current scope.
This way functions and variables can be imported.
Default filetype is ".js".

Variable | Description
 ------------------------- | -------------------------
file | The file to import

**Exceptions:**
* _**InternalError**: Thrown when no application is found in application scope._

<br />

**Example:**
```javascript
import("date");
FormatDate(new Date());
```

<br />

### redirect(url)
redirect takes an url and redirects a HttpResponse to the given url.

Variable | Description
 ------------------------- | -------------------------
url | A url to redirect to


<br />

**Example:**
```javascript
redirect("https://google.com/search?q=hello+world");
```

<br />

