# Core

## [[Functions | Functions]]
_Functions class contain functions that are injected directly into the engine._


**functions**:
* [[include(file,variables) | Functions#includefilevariables]]
* [[load(file,variables) | Functions#loadfilevariables]]
* [[out(value) | Functions#outvalue]]
* [[outLine(value) | Functions#outlinevalue]]
* [[import(file) | Functions#importfile]]
* [[redirect(url) | Functions#redirecturl]]
* [[unsafe(function) | Functions#unsafefunction]]

<br>

## [[HTTP | HTTP]]
_Sends HTTP requests._


**functions**:
* [[execute(connectionName,query,options) | HTTP#executeconnectionnamequeryoptions]]

<br>

## [[IO | IO]]
_IO class contains methods for file and directory manipulation._


**functions**:
* [[writeText(file,content) | IO#writetextfilecontent]]
* [[writeBytes(file,content) | IO#writebytesfilecontent]]
* [[readText(file) | IO#readtextfile]]
* [[readBytes(file) | IO#readbytesfile]]
* [[deleteFile(file) | IO#deletefilefile]]
* [[copyFile(source,destination) | IO#copyfilesourcedestination]]
* [[moveFile(source,destination) | IO#movefilesourcedestination]]
* [[moveDirectory(source,destination) | IO#movedirectorysourcedestination]]
* [[getFiles(directory) | IO#getfilesdirectory]]
* [[getDirectories(directory) | IO#getdirectoriesdirectory]]
* [[fileExists(file) | IO#fileexistsfile]]
* [[directoryExists(directory) | IO#directoryexistsdirectory]]
* [[createDirectory(directory) | IO#createdirectorydirectory]]
* [[deleteDirectory(directory) | IO#deletedirectorydirectory]]

**[[examples | IO#examples]]**
<br>

## [[Log | Log]]
_Log class contains methods for logging to a file._


**functions**:
* [[write(log) | Log#writelog]]

<br>

## [[Session | Session]]
_Sessions are implemented using ASP.NET. You can use the session to store and retrieve values._


**functions**:
* [[get(key) | Session#getkey]]
* [[set(key,value) | Session#setkeyvalue]]
* [[remove(key) | Session#removekey]]
* [[clear() | Session#clear]]
* [[getAll() | Session#getall]]

**examples**:
* [[Functions implementation | Session#Functions-implementation]]

<br>

## [[SQL | SQL]]
_SQL class contains basic methods for communicating with SQL databases configured in the config._


**functions**:
* [[execute(connectionName,query) | SQL#executeconnectionnamequery]]

**examples**:
* [[Query's | SQL#Querys]]

<br>

## [[XDoc | XDoc]]
_A Compatibility class for XDoc, to ensure possibility of usage of XDoc with NetJS._


**functions**:
* [[include(name,parameters) | XDoc#includenameparameters]]
* [[load(name,parameters) | XDoc#loadnameparameters]]
* [[get(key,context,id) | XDoc#getkeycontextid]]
* [[set(key,context,id,value) | XDoc#setkeycontextidvalue]]

<br>

## [[Async | Async]]


**functions**:
* [[waitAll(function1,function2,functionN) | Async#waitallfunction1function2functionn]]
* [[waitAny(function1,function2,functionN) | Async#waitanyfunction1function2functionn]]
* [[run(function1,function2,functionN) | Async#runfunction1function2functionn]]

<br>

## [[Base64 | Base64]]


**functions**:
* [[decode(base64) | Base64#decodebase64]]
* [[encode(s) | Base64#encodes]]

<br>

# Server





## [[Request | Request]]


**functions**:
* [[getCookie(name) | Request#getcookiename]]
* [[getCookies() | Request#getcookies]]
* [[getHeader(name) | Request#getheadername]]
* [[getHeaders() | Request#getheaders]]
* [[getUrl() | Request#geturl]]
* [[getPath() | Request#getpath]]
* [[getParameter(name) | Request#getparametername]]
* [[getParameters() | Request#getparameters]]
* [[getContent() | Request#getcontent]]
* [[getEncoding() | Request#getencoding]]
* [[getMethod() | Request#getmethod]]
* [[isSecure() | Request#issecure]]
* [[getForm() | Request#getform]]
* [[getSessionId() | Request#getsessionid]]
* [[getUser() | Request#getuser]]
* [[getFileCount() | Request#getfilecount]]
* [[getFile(index) | Request#getfileindex]]
* [[saveFile(index,name) | Request#savefileindexname]]

<br>

## [[Response | Response]]


**functions**:
* [[setCookie(name,value,options) | Response#setcookienamevalueoptions]]
* [[removeCookie(name) | Response#removecookiename]]
* [[setHeader(name,value) | Response#setheadernamevalue]]
* [[removeHeader(name) | Response#removeheadername]]
* [[sendBytes(bytes) | Response#sendbytesbytes]]
* [[sendFile(name) | Response#sendfilename]]
* [[setStatusCode(statusCode) | Response#setstatuscodestatuscode]]
* [[setStatusDescription(statusDescription) | Response#setstatusdescriptionstatusdescription]]
* [[setEncoding(encoding) | Response#setencodingencoding]]

<br>
