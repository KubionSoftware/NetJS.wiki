# IO
IO class contains methods for file and directory manipulation.



## Index

**functions**:
* [writeText(file,content)](#writetextfilecontent)
* [writeBytes(file,content)](#writebytesfilecontent)
* [readText(file)](#readtextfile)
* [readBytes(file)](#readbytesfile)
* [deleteFile(file)](#deletefilefile)
* [copyFile(source,destination)](#copyfilesourcedestination)
* [moveFile(source,destination)](#movefilesourcedestination)
* [moveDirectory(source,destination)](#movedirectorysourcedestination)
* [getFiles(directory)](#getfilesdirectory)
* [getDirectories(directory)](#getdirectoriesdirectory)
* [fileExists(file)](#fileexistsfile)
* [directoryExists(directory)](#directoryexistsdirectory)
* [createDirectory(directory)](#createdirectorydirectory)
* [deleteDirectory(directory)](#deletedirectorydirectory)

[**examples**](#examples)<br>



## Functions
### writeText(file,content)
Writes text into a file.


Variable | Description
------------------------- | ------------------------
file | A filename (string)
content | The text to be written (string)




<br>


**Example:**


```javascript
IO.writeText("data.json", "Hello World!");
```

<br>

### writeBytes(file,content)
Writes bytes into a file.


Variable | Description
------------------------- | ------------------------
file | A filename
content | The bytes to be written (Uint8Array)




<br>


**Example:**


```javascript
IO.writeBytes("image.png", bytes);
```

<br>

### readText(file)
Reads and returns text content of a file.


Variable | Description
------------------------- | ------------------------
file | A filename to read from (string)

**Returns:**
The content of the file (string)



<br>


**Example:**


```javascript
var text = IO.readText("data.json");
```

<br>

### readBytes(file)
Reads and returns binary content of a file.


Variable | Description
------------------------- | ------------------------
file | A filename to read from (string)

**Returns:**
The binary content of the file (Uint8Array)



<br>


**Example:**


```javascript
var bytes = IO.readBytes("image.png");
```

<br>

### deleteFile(file)
Deletes a file.


Variable | Description
------------------------- | ------------------------
file | A filename to delete




<br>


**Example:**


```javascript
IO.deleteFile("data.json");
```

<br>

### copyFile(source,destination)
Copies a file.


Variable | Description
------------------------- | ------------------------
source | The file to copy
destination | The file to copy to




<br>


**Example:**


```javascript
IO.copyFile("a.txt", "b.txt");
```

<br>

### moveFile(source,destination)
Moves/renames a file.


Variable | Description
------------------------- | ------------------------
source | The source location
destination | The destination




<br>


**Example:**


```javascript
IO.moveFile("a.txt", "files/b.txt");
```

<br>

### moveDirectory(source,destination)
Moves/renames a directory.


Variable | Description
------------------------- | ------------------------
source | The source location
destination | The destination




<br>


**Example:**


```javascript
IO.moveDirectory("files", "documents/files");
```

<br>

### getFiles(directory)
Get all files in a directory.


Variable | Description
------------------------- | ------------------------
directory | The directory path




<br>


**Example:**


```javascript
var files = IO.getFiles("documents");
```

<br>

### getDirectories(directory)
Get all directories in a directory.


Variable | Description
------------------------- | ------------------------
directory | The directory path




<br>


**Example:**


```javascript
var directories = IO.getDirectories("documents");
```

<br>

### fileExists(file)
Checks if the file exists.


Variable | Description
------------------------- | ------------------------
file | The file path




<br>


**Example:**


```javascript
var exists = IO.fileExists("name.txt");
```

<br>

### directoryExists(directory)
Checks if the directory exists.


Variable | Description
------------------------- | ------------------------
directory | The directory path




<br>


**Example:**


```javascript
var exists = IO.directoryExists("documents");
```

<br>

### createDirectory(directory)
Creates a new directory.


Variable | Description
------------------------- | ------------------------
directory | The directory path




<br>


**Example:**


```javascript
IO.createDirectory("documents");
```

<br>

### deleteDirectory(directory)
Deletes a directory.


Variable | Description
------------------------- | ------------------------
directory | The directory path




<br>


**Example:**


```javascript
IO.deleteDirectory("documents");
```

<br>

## Examples

IO can read, write and delete a file:

```javascript
var file = "example.txt";
IO.write(file, "Hello World!");
console.log(IO.read(file); //prints: Hello World!
IO.deleteFile(file);
```


<br>

