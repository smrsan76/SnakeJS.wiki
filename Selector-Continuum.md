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
For example: `S(".class > div").` + (After Selector) Functions.

### Mode 2: Look like `$(DOM-Element)` in jQuery
Enter a **taken element**.
For example:

`var element = document.getElementById('blobblob'); /*OR*/ $("#blobblob")[0]; /*OR*/ S("#blobblob")[0];
S(element).` + (After Selector) Functions.

### Mode 3: Look like **(NOTHING!)**
Enter an **array of taken elements and/or css query and/or another array**.
For example:

`S([".class", element1, '#id', ['.class', element3, "#id"], element2])` + (After Selector) Functions.

> WARNING: Use _**utmost**_ **2 nested arrays** in selector function, otherwise, the 3rd nested array will completely put in selection.

## What selector function returns
The selector function returns an array that has some additional functions for manipulating DOM-Elements or AJAX objects. It means the returned array has some functions in addition to functions like: toString, join, pop, push, etc.
This returned array lets you put selector function in another selector function(s). For example:

`S(S(S(S(S(S(S(".class"))))))) == S(".class");`

According to this ability, it is not necessary to use nested arrays, because each nested selector function can select 2 other nested arrays. For using infinitely nested selector functions, you can use this code as an example:

`S([".class", S(["#id", element1, S(S("#id"), [element2, ".class"])]), ... ]) ` and so on.