# How to use selector function
The selector function used to:
* Catch one or multiple DOM-Elements
* Manipulate DOM-Elements
* Execute a string command
* Catch a XMLHttpRequest object (AJAX)
* Manipulate XMLHttpRequest object (AJAX)

In **SnakeJS** library, use S() function like $() function in **jQuery**.

> Selector function == S()

## Catching elements
Before manipulating DOM-Elements, these elements should be taken using S() function. for doing this job, you should use these following modes to select DOM-Elements.

### Mode 1: Look like `document.querySelectorAll([CSS Selection Query]);`
Enter a **css selection query**.
For example:
```javascript
S(".class > div").//+ (After Selector) Functions.
```


### Mode 2: Look like `$(DOM-Element)` in jQuery
Enter a **taken element**.
For example:

```javascript
var element = document.getElementById('blobblob'); /*OR*/ $("#blobblob")[0]; /*OR*/ S("#blobblob")[0];
S(element).//+ (After Selector) Functions.
```

### Mode 3: Look like **(NOTHING!)**
Enter an **array of taken elements and/or css query and/or another array**.
For example:

```javascript
S([".class", element1, '#id', ['.class', element3, "#id"], element2]).//+ (After Selector) Functions.
```

> WARNING: Use _**utmost**_ **2 nested arrays** in selector function, otherwise, the 3rd nested array will completely put in selection.

## What selector function returns
The selector function returns an array that has some additional functions for manipulating DOM-Elements or AJAX objects. It means the returned array has some functions in addition to functions like: toString, join, pop, push, etc.
This returned array lets you put selector function in another selector function(s). For example:

```javascript
S(S(S(S(S(S(S(".class"))))))) == S(".class");
```

According to this ability, it is not necessary to use nested arrays, because each nested selector function can select 2 other nested arrays. For using infinitely nested selector functions, you can use this code as an example:

```javascript
S([".class", S(["#id", element1, S(S("#id"), [element2, ".class"])]), ... ])
```
and so on.

## How to ordering selected elements
To do this job, there is 2 usage modes:
### Mode 1
Put the ordering value (or **index**) in the second argument of selector. For example:

```javascript
S(".class",index)
```

### Mode 2
Put the ordering value in the last value of array. For example:

```javascript
S([".class","#id",element,index])
```

### Types of index value
* Number: selecting just an element
 * 1,2,3, ...
* Command String (**There is a $ sign at the first of it**): selecting one or multiple elements
 * "$odd" or `$even` or `$first` or `$last` {Case-insensitive}

#### Examples 1
This code selects odd selected elements that they have "className" class.

```javascript
S(".className","$OdD");
```
#### Examples 2
This code selects even selected elements that they have "className" class.

```javascript
S(".className","$eVEN");
```
#### Examples 3
These codes select the first selected element that has "className" class.

```javascript
S(".className",0);` OR `S(".className","$FIRST");
```
#### Examples 4
These codes select the last selected element that has "className" class.

```javascript
S(".className","$LAST");
```

# Commands
Every string commands, starts with "$". There are too many commands that they has defined in SnakeJS. You could define your own commands, too. but "how to develop commands of selector" is one of the latest tutorials. Commands are just a string that you could put them in the first argument of selector function to use it's abilities. Sometimes, commands could access to the second argument of selector function to get their required values. There is some builtin string commands that they are listed in a list below:
* "$AJAX" >> To get an AJAX (XMLHttpRequest) Object.
* "$about" >> To get specifications of a version of SnakeJS.
* "$arr" >> To get an empty array.
* "$reg" >> To get a regexp value
* "$new" >> To get a new DOM-Element

> Note: The command strings are case-insensitive

### Examples Of Command Usage
#### Usage Of "$new"

```javascript
var div = S("$NEW","div"); //Instead of >> document.createElement("div");
```

#### Usage Of "$arr"

```javascript
var arr = S("$Arr"); //Instead of >> [] OR new Array()
```

## What will have learned in the next page:
* [removing elements](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#removing-elements)
* [appendChild](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#appendchild)
* [before](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#before)
* [after](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#after)
* [html](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#html)
* [text](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#text)
* [val](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#val)
* [each](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#each)
* [get](https://github.com/smrsan76/SnakeJS/wiki/Basic-Functions#get)