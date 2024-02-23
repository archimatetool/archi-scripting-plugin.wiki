> [!NOTE]
> Attributes and methods described in this section are shared by more than one type of object

## Contents
[.labelExpression](#labelexpression)  
[.labelValue](#labelvalue)  

---

### .labelExpression
Applies to visual object, connection, and folder.

Get/set the label expression of a visual object, connection, or folder.

```js
// Getters
var expression = object.getLabelExpression();
var expression = object.labelExpression;
var expression = object.attr("label-expression");

// Setters
object.setLabelExpression("${name}");
object.labelExpression = "${name}";
object.attr("label-expression", "${name}");
```

### .labelValue
Applies to visual object, connection, and folder.

Returns the calculated value of a visual object, connection, or folder's label expression.

```js
var value = object.labelValue;
```