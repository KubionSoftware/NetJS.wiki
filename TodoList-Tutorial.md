# Getting started

In this tutorial we are going to make a simple Todo List.

### Goals:

- Adding, changing and removing items of a list
- Changing the order of a list
-  Making a TodoList in a web-app



## Adding, changing and removing items of a list

NetJS uses the JavaScript language with extended features for programming on the backend. For more information on Javascript, please see https://developer.mozilla.org/en/docs/Web/JavaScript .

The use of JavaScript enables developers to make readable code with a low learning curve. For example, The basic features of a todo list (adding, changing and removing items) can be implemented like the following:

```javascript
var todoList = [];

var item = {title:"Mytitle", checked:false};
todoList.push(item); //list ->  [{title:"Mytitle", checked:false}]
todoList.push({title:"Second Item", checked:false});
todoList.push({title:"Third Item", checked:false});

todoList.splice(0, 1);
todoList[1].title = "Changed Item";
```

Here we make a list "todoList" which we use to store objects. We can use splices to insert or remove items from the list and with using an index, we have access to the item objects.



## Changing the order of a list

Like JavaScript, we can use functions to define a set of commands. This way more complex tasks can be (re)used.

```javascript
function switchOrder(list, from, to) {
    if(list.length >= from && list.length >= to) {
        var changeItem = list.splice(from, 1)[0];
        list.splice(to, 0, changeItem);
    }
    return list;
}

todoList = switchOrder(todoList, 0, 2); 
```



## Making a TodoList in a web-app

With the code above, the functionality of a todo list is made. Now we want to make this into a web-app.
To setup a web-app, please see the installation instructions.

### Router

First we need a router. This way, we can define what needs to be done with the incoming requests. We split the router into 6 routes:

```javascript
var todoList = Session.get("list");
if(todoList == null) {
    todoList = [];
}

switch(Request.getPath().join("/")) {
case "list/add":
    break;

case "list/edit":
    break;

case "list/switch":
    break;

case "list/remove":
    break;

case "list":
    break;

default:
    redirect("/list");
    break;
}

Session.set("list", todoList);
redirect("/list");
```

"list" will be the main page, any other page will fire a set of commands and/or redirect to "list". The list will be saved in the Session so it will exist among multiple browsers using the same Session. Because (almost) every case needs to read and write to the list, we get and set these outside of the switch scope. Now we need to make the application logic:

### List/add

List/add will contain the logic for adding an Item to the list.

```javascript
case "list/add":
    var title = Request.getForm()["title"];
    todoList.push({title:title});
```

Request contains the information of the incoming requests, e.g. the path, parameters and form data.



### List/edit

List/edit will contain the logic for editing an item of the list. Checks will be done to make sure there will be no errors.

```javascript
case "list/edit":
    var form = Request.getForm();
    var title = form["title"];
    var index = parseInt(form["ID"]);
    var checked = form["checked"];
    if(todoList != [] && title != "" && todoList.length >= index) {
        todoList[index].title = title;
    }
    todoList[index].checked = checked;
```



### List/switch

List/switch uses the function [switchOrder](#changing-the-order-of-a-list) which we defined above.

```javascript
case "list/switch":
    var index = parseInt(Request.getForm()["ID"]);
    var move = parseInt(Request.getForm()["move"]);
    if(todoList != [] && todoList.length >= index && (index > 0 ||todoList.length >= index + 1)) {
        todoList = switchOrder(todoList, index, index + move);
    }
```



### List/remove

List/remove removes an item at the given index from the list.

```javascript
case "list/remove":
    var index = parseInt(Request.getParameter("ID"));
    if(todoList.length >= index) {
        todoList.splice(index, 1);
    }
```



### List

List shows a page with our todo list. Include is a feature with which you can activate other files or show HTML files to the cliënt while injecting data.

```javascript
case "list":
     return include("list.html", {todoList:todoList});
```



All together, we get the following code:

```javascript
function switchOrder(list, from, to) {
    if(list.length >= from && list.length >= to) {
        var changeItem = list[from];
        list.splice(from, 1);
        list.splice(to, 0, changeItem);
    }
    return list;
}

var todoList = Session.get("list");
if(todoList == null) {
    todoList = [];
}

switch(Request.getPath().join("/")) {
case "list/add":
    var title = Request.getForm()["title"];
    todoList.push({title:title});

case "list/edit":
    var form = Request.getForm();
    var title = form["title"];
    var index = parseInt(form["ID"]);
    var checked = form["checked"];
    if(todoList != [] && title != "" && todoList.length >= index) {
        todoList[index].title = title;
    }
    todoList[index].checked = checked;

case "list/switch":
    var index = parseInt(Request.getForm()["ID"]);
    var move = parseInt(Request.getForm()["move"]);
    if(todoList != [] && todoList.length >= index && (index > 0 ||todoList.length >= index + 1)) {
        todoList = switchOrder(todoList, index, index + move);
    }

case "list/remove":
    var index = parseInt(Request.getParameter("ID"));
    if(todoList.length >= index) {
        todoList.splice(index, 1);
    }
    
case "list":
     return include("list.html", {todoList:todoList});

default:
    return redirect("/list");
}

Session.set("list", todoList);
redirect("/list");
```



### HTML

As we saw at  case "list":  we include a HTMLfile and push the todo list into it. In the HTML file we can access the list object using  \${todolist}  . Keep in mind that   \${myVariable}  's are variable, statements or functions that are processed before the file is send to the browser.

*list.html*

```html
<link rel="stylesheet" type="text/css" href="/src/list.css">
<div id="list">
    ${todoList.forEach(function(todoItem, index) {include("item.html", {item:todoItem, index:index, length:todoList.length})})}
</div>
<form class="add" action="list/add" method="POST">
    <input type="text" name="title"/>
    <button type="submit">Add</button>
</form>
```

In list.html we include a CSS file, add a form to add items but more importantly: we have a div "list" in which we include an item.html file for each item in the todo list with the Item itself and the index of the item injected. This way we can separate information and structure about the list and information of the item itself.

*item.html*

```html
<div class="todo-container ${item.checked}">
    <form class="edit" method="POST" action="list/edit">
        <input type="checkbox" name="checked"  onclick="submit()" ${item.checked} value="checked"/>
        <input type="text" name="title" value="${item.title}" onblur="submit()" class="todo-input"/>
        <input hidden name="ID" value="${index}" />
        <button type="submit" >Edit</button>
    </form>
    <form class="remove" method="DELETE" action="list/remove">
        <button type="submit()" name="ID" value="${index}">Remove</button>
    </form>
    <form class="switch" method="POST" action="list/switch">
        <input hidden name="ID" value="${index}" />
        ${index > 0 ? `<button class="btn up" type="submit" name="move" value="-1">Up</button>` : ''}
        ${index != (length - 1) ? `<button class="btn down" type="submit" name="move" value="1">Down</button>` : ''}
    </form>
</div>
```

In item.html we have a few forms for manipulation of the item. The first form contains the item title and is for editing and checking off the item, the second form is for removing the item from the list and the last form is for switching the index of the item. We can use a NetJS statement to add conditions to the buttons 'up' and 'down'.

There you go! Now we have a working todo list in the browser. As you saw in list.html, we can also use CSS in our web-app.



### CSS (optional)

We can use CSS as normal. In this case, we style up the location of buttons and we make items line-through if they are checked:

*style.css*

```
#list .todo-container.checked .todo-input {
    text-decoration: line-through;
}

.edit {
    float: left;
}

.switch {
    width: 6em;
}

.remove {
    padding-left: 15em;
}

.add {
    width: 13em;
}
```

Ofcourse, you can add your own CSS to make it look even better!