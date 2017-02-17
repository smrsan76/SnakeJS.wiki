In this page, you will know how to use functions of selected elements.
# Removing Elements
remove() function helps you to remove selected DOM-Elements easier.
The code below shows you how to remove selected elements that "selections" is as their class name.

```javascript
S(".selections").remove();` Equals with `$(".selections").remove();
```

> WARNING: This function will terminate the selector continuum. NEVER use any function after that because it doesn't return selections and functions.

# appendChild
appendChild() function helps you to clone a DOM-Element for each selected element as their child. at first, a DOM-Element should be put in it's first argument. This DOM-Element will be copied for each selected element and then, all of copied (_cloned_) elements will be appended to children of selected elements. For example:

```javascript
var elem = S("$new","div")[0];
S(".class").appendChild(elem);
```

This appendChild() function returns selected elements that they have "class" as their class name. If you wanna return appended elements, put a true value in the second argument of appendChild() function.

```javascript
var elem = S("$new","div")[0];
S(".class").appendChild(elem,true);
//After it, next functions effects on appended elements (children).
```

# before
It's same as appendChild() function. The difference is that before() function puts the entered DOM-Element before selected elements. You could enter a boolean value in it's second argument to change the selection from selected elements to entered elements (**The cloned elements**). For example:

```javascript
S(".class").before(elem,false/*default*/);
//After it, next functions effects on selected elements (With "class" className)
```

```javascript
S(".class").before(elem,true);
//After it, next functions effects on entered elements (the cloned elements from elem variable)
```

# after
It's same as before() function but it's inversed.

# html
You could use it to change **innerHTML** property of all selected elements.

```javascript
S(".selection").html("<p>Hello, World!</p>");//SnakeJS
```

Same as it

```javascript
$(".selection").html("<p>Hello, World!</p>");//jQuery
```

And, same as it

```javascript
var elems = document.querySelectorAll(".selection");

for(var i=0; i<elems.lenght; i++){
	elems[i].innerHTML = "<p>Hello, World!</p>";
}//Pure JavaScript
```

# text
You could use it to change **textContent** property of all selected elements.

```javascript
S(".selection").text("Hello, World!");//SnakeJS
```

Same as it

```javascript
$(".selection").text("Hello, World!");//jQuery
```

And, same as it

```javascript
var elems = document.querySelectorAll(".selection");

for(var i=0; i<elems.lenght; i++){
	elems[i].textContent = "Hello, World!";
}//Pure JavaScript
```

# val
You could use it to change **value** property of all selected elements.

```javascript
S(".selection").val("some value");//SnakeJS
```

Same as it

```javascript
$(".selection").val("some value");//jQuery
```

And, same as it

```javascript
var elems = document.querySelectorAll(".selection");

for(var i=0; i<elems.lenght; i++){
	elems[i].value = "some value";
}//Pure JavaScript
```

# each
This function does a given function on all selected elements. For example:

```javascript
S(".selection").each(function(){ alert(this.nodeName) });//SnakeJS
```

```javascript
$(".selection").each(function(){ alert(this.nodeName) });//jQuery
```

```javascript
var elems = document.querySelectorAll(".selection");

for(var i=0; i<elems.lenght; i++){
	
	elems[i].___FUNCTION___ = function(){
		
		alert(this.nodeName);
		
	};
	
	elems[i].___FUNCTION___();
	elems[i].___FUNCTION___ = undefined;
	
}//Something like this in pure javascript
```

# get
If you wanna get an element between selected elements by selector function, you could use it. For example:

```javascript
S(".selection").get(0);//The first selected element
```

> **NOT-RECOMMENDED**: For making faster programs, do not use it at all. Use this code instead:
```javascript
S(".selection")[0];//The first selected element, too
```

## What will have learned in the next page:
* [c$$](https://github.com/smrsan76/SnakeJS/wiki/Styling#c)
* [css](https://github.com/smrsan76/SnakeJS/wiki/Styling#css)
* [realStyle](https://github.com/smrsan76/SnakeJS/wiki/Styling#realstyle)