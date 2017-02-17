In this page, you will have learned everything about styles (**CSS**) in JavaScript.
# c$$
To apply your styles better in javascript, you could use c$$() function. This function has several modes of usage.
### Mode 1
In this mode, there is no difference between this and css() function in jQuery. For example:
```javascript
S(".selection").c$$({ display:"none" });//SnakeJS
```
Equals to
```javascript
$(".selection").css({ display:"none" });//jQuery
```
And, equals to
```javascript
var elems = document.querySelectorAll(".selection");

for(var i=0; i<elems.length; i++){
	elems[i].style.display = "none";
}//In pure JavaScript
```
### Mode 2
This mode helps you to apply your styles like entering stylesheets in the **style attribute** of a tag. For example:
```javascript
S(".selection").c$$("display: block;BACK Gr  o U Nd- Color    : #09f");//SnakeJS
```
This example shows you that this function is not sensitive for lower/uppercase of characters and whitespaces in css properties. (**Not in css values**).
> DANGER: **NEVER** put a semicolon at the end of your **css string** like the example below:
```javascript
S(".selection").c$$("display: block;");//The last semicolon will never let you to execute your other codes
```

### Mode 3
You could use both of _Mode 1_ and _Mode 2_ in this mode. This code below, shows you how to use both of these:
```javascript
S(".selection").c$$("back GrouND-COL       or   :#009fff",{ display: "BLOCK", width: "100px", height: "50px" });
```
> Note: At first, the styles in object mode will be processed and after that, the styles in string mode. **EVEN** if you put the string mode, first. For example:
```javascript
S(".selection").c$$("DIS PLAY:none",{ display:"block" });//The display will be equals to "NONE" !
```

# to be continued