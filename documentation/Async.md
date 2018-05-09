# Async




## Index

**functions**:
* [waitAll(function1,function2,functionN)](#waitallfunction1function2functionn)
* [waitAny(function1,function2,functionN)](#waitanyfunction1function2functionn)
* [run(function1,function2,functionN)](#runfunction1function2functionn)




## Functions
### waitAll(function1,function2,functionN)
Runs multiple functions parallel and continues when all are done.


Variable | Description
------------------------- | ------------------------
function1 | A function to execute
function2 | A function to execute
functionN | A function to execute




<br>


**Example:**


```javascript
Async.waitAll(
    () => SQL.execute("query1"),
    () => SQL.execute("query2"),
    () => IO.writeText("big file")
);
```

<br>

### waitAny(function1,function2,functionN)
Runs multiple functions parallel and continues when one of them is done.


Variable | Description
------------------------- | ------------------------
function1 | A function to execute
function2 | A function to execute
functionN | A function to execute




<br>


**Example:**


```javascript
Async.waitAny(
    () => task1(),
    () => task2(),
    () => task3()
);
```

<br>

### run(function1,function2,functionN)
Runs multiple functions parallel and continues immediately. It doesn't wait for them to be done.


Variable | Description
------------------------- | ------------------------
function1 | A function to execute
function2 | A function to execute
functionN | A function to execute




<br>


**Example:**


```javascript
Async.run(
    () => SQL.execute("query1"),
    () => SQL.execute("query2"),
    () => IO.writeText("big file")
);
```

<br>
