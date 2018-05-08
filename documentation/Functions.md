# Functions
Functions class contain functions that are injected directly into the engine.



## Index

**functions**:
* [include(file,variables)](#includefilevariables)
* [load(file,variables)](#loadfilevariables)
* [out(value)](#outvalue)
* [outLine(value)](#outlinevalue)
* [import(file)](#importfile)
* [redirect(url)](#redirecturl)
* [unsafe(function)](#unsafefunction)




## Functions
### include(file,variables)
include takes a file, runs the code in the file and writes the result to the output buffer.
If an object is given as second parameter, those variables will be set in the code before execution.
Default filetype is ".js".


Variable | Description
------------------------- | ------------------------
file | The file to include
variables | An object with variables to setup the file before execution


<br>

**Example:**

```javascript
include("renderLayout.js", {loggedIn: true});
```

<br>

### load(file,variables)
load takes a file, runs the code in the file and returns the value.
If an object is given as second parameter, those variables will be set in the code before execution.
Default filetype is ".js".


Variable | Description
------------------------- | ------------------------
file | The file to load
variables | An object with variables to setup the file before execution


<br>

**Example:**

```javascript
var output = load("renderLayout.js", {loggedIn: true});
```

<br>

### out(value)
out writes a string to the output buffer


Variable | Description
------------------------- | ------------------------
value | The string to write


<br>

**Example:**

```javascript
out(JSON.stringify(data));
```

<br>

### outLine(value)
outLine writes a string to the output buffer and appends a newline


Variable | Description
------------------------- | ------------------------
value | The string to write


<br>

**Example:**

```javascript
outLine(JSON.stringify(data));
```

<br>

### import(file)
import takes a file and runs the code in the file with the current scope.
This way functions and variables can be imported.
Default filetype is ".js".


Variable | Description
------------------------- | ------------------------
file | The file to import


<br>

**Example:**

```javascript
import("date");
FormatDate(new Date());
```

<br>

### redirect(url)
redirect takes an url and redirects a HttpResponse to the given url.


Variable | Description
------------------------- | ------------------------
url | A url to redirect to


<br>

**Example:**

```javascript
redirect("https://google.com/search?q=hello+world");
```

<br>

### unsafe(function)
Runs unsafe code (loops)


Variable | Description
------------------------- | ------------------------
function | The function to execute


<br>

**Example:**

```javascript
unsafe(function(){
while(true){}
});
```

<br>

<br>

**Example:**

```javascript
redirect("https://google.com/search?q=hello+world");
```

<br>
