# attr
This function is same as attr() function in jQuery but there is some differences between these functions:

1. In SnakeJS, you could use both object and string arguments together.

2. In jQuery, you could use function to make dynamic values for attributes. [for more info](http://api.jquery.com
/attr/#attr-attributeName-function)

> Of course: you could do number (2) in versions after v0.0.0.2 version.

## Main syntax(es)

### String mode
```javascript
S(element | "query").attr("attribute_1",value_1,"attribute_n",value_n);
```

### Object mode
```javascript
S(element | "query").attr({ attribute_1:value_1, attribute_n:value_n });
```

### Both String & Object mode
```javascript
S(element | "query").attr("attribute_n","value_n",{ attribute_m:value_m },"attribute_l",value_l);
```

### Retrieving value of an attribute
```javascript
S(element | "query").attr("attribute");
```

### Both Set & Get attribute values
```javascript
/*Getting the value of attribute_name*/
S(element | "query").attr(/*[Set values in string/object mode]*/ ,"attribute_name");
```

### Replace all of values or append new values to them ?
Sometimes, you don't want to change values. However, you want to append some new values to them. for this case, you could use a flag at the end of attr() function arguments to specify that you don't want to change the last values. There is just two states:

```
TRUE: Add new values to old values.
(DEFAULT FLAG) FALSE: Replace the whole values to new values.
```

# to be continued