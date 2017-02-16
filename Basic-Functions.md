In this page, you will know how to use functions of selected elements.
# Removing Elements
remove() function helps you to remove selected DOM-Elements easier.
The code below shows you how to remove selected elements that "selections" is as their class name.

`S(".selections").remove();` Equals with `$(".selections").remove();`

> WARNING: This function will terminate the selector continuum. NEVER use any function after that because it doesn't return selections and functions.

# appendChild
appendChild() function helps you to clone a DOM-Element for each selected element as their child. at first, a DOM-Element should be put in it's first argument. This DOM-Element will be copied for each selected element and then, all of copied (_cloned_) elements will be appended to children of selected elements. For example:

`var elem = S("$new","div")[0];
S(".class").appendChild(elem);`

This appendChild() function returns selected elements that they have "class" as their class name. If you wanna return appended elements, put a true value in the second argument of appendChild() function.

`var elem = S("$new","div")[0];
S(".class").appendChild(elem,true);/*After it, next functions effects on appended elements (_children_).*/`

# to be continued