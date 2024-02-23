# Table of contents

[[All Objects|All-Objects]]  
[[Model|Model]]  
[[Elements|Elements]]  
[[Relationships|Relationships]]  
[[Folder|Folder]]  
[[View|View]]  
[[Visual Objects|Visual-Objects]]  
[[Visual Connections|Visual-Connections]]  
[[Shared Methods|Shared-Methods]]  

## Visual Objects
[.add(element)](#addelement2)  
[.bounds](#bounds)  
[.borderType](#bordertype)  
[.concept](#concept)  
[.createObject()](#createobject2)  
[.createViewReference()](#createviewreference2)  
[.deriveLineColor](#deriveLineColor)  
[.figureType](#figuretype)  
[.fillColor](#fillcolor)  
[.fontColor](#fontcolor)  
[.fontName](#fontname)  
[.fontSize](#fontsize)  
[.fontStyle](#fontstyle)  
[.iconColor](#iconColor)  
[.image](#image)  
[.imageSource](#imageSource)  
[.imagePosition](#imagePosition)  
[.gradient](#gradient)  
[.labelExpression](#labelexpression)  
[.labelValue](#labelvalue)  
[.lineColor](#linecolor)  
[.lineWidth](#linewidth)  
[.opacity](#opacity)  
[.outlineOpacity](#outlineopacity)  
[.refView](#refView)  
[.showIcon](#showIcon)  
[.text](#text)  
[.textAlignment](#textalignment)  
[.textPosition](#textposition)  
[.view](#view)  

## Visual Connections
[.addRelativeBendpoint()](#addrelativebendpoint)  
[.deleteAllBendpoints()](#deleteallbendpoints)  
[.deleteBendpoint()](#deletebendpoint)  
[.labelVisible](#labelvisible)  
[.relativeBendpoints](#relativebendpoints)  
[.setRelativeBendpoint](#setRelativeBendpoint)  
[.source](#sourceConnection)  
[.style](#style)  
[.target](#targetConnection)  


---

## Visual Objects
> Attributes and methods described in this section are available only on [[Visual Objects|jArchi-API-Overview#anatomy-of-a-model-in-archi]] (i.e., boxes and connections that appear on a diagram and inherit from DiagramModelObject and DiagramModelConnection).

> Colors are coded as hex triplet (red, green, blue) with a leading hash. For example red is coded as "#ff0000".

### <a id="addelement2"></a> .add(element)
Create and return a new nested visual object referencing an ArchiMate element with given bounds.

`element` is an existing ArchiMate element.

Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

```js
add(element, x, y, width, height) 
```

Example:

```js
var object= groupObject.add(businessActor, 10, 200, -1, -1);
var object= groupObject.add(businessRole, 10, 200, 50, 70);
```

### .borderType
Get/set the border type for Note and Group objects.

Allowed values for Notes are defined as constants:

```
BORDER.DOGEAR (value of 0)
BORDER.RECTANGLE (value of 1)
BORDER.NONE (value of 2)
```

```js
note.borderType = BORDER.DOGEAR;
```

Allowed values for Groups are defined as constants:

```
BORDER.TABBED (value of 0)
BORDER.RECTANGLE (value of 1)
```

```js
group.borderType = BORDER.TABBED;
```


### .bounds
Get/set the bounds of a visual object.
Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

x, y, width and height are optional

```js
diagramObject.bounds = {x: 10, y: 10, width: 120, height: 55};
diagramObject.bounds = {x: 10, y: 10, width: -1, height: -1};
diagramObject.bounds = {x: 10, y: 10};
```

```js
var x = diagramObject.bounds.x;
var y = diagramObject.bounds.y;
var width = diagramObject.bounds.width;
var height = diagramObject.bounds.height;
```

### .concept
Get the ArchiMate concept related to a visual object or connection.
```js
var concept = object.concept; // => given that object is a View Object, return the related ArchiMate concept
var concept = connection.concept; // => given that connection is a View Connection, return the related ArchiMate concept
```

### <a id="createobject2"></a> .createObject()
Create and return a new visual object of type with given bounds.

`type` can be one of `diagram-model-note` (or `note`) or `diagram-model-group` (or `group`)

Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

```js
createObject(type, x, y, width, height)
```

Example:

```js
var group = selectedView.createObject("diagram-model-group", 10, 200, -1, -1); // Create top-level Group
var note = group.createObject("diagram-model-note", 10, 10, 150, 70); // Add a Note in this Group
```

### <a id="createviewreference2"></a> .createViewReference()
Create and return a new View reference object with given bounds.

`view` is an existing View (diagram model)

Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

```js
createViewReference(view, x, y, width, height)
```

Example:

```js
var view1 = $('view').get(0); // Choose first view in the model
var diagramElement = ...; // Get an element in another View
var viewRef = diagramElement.createViewReference(view1, 10, 10, -1, -1); // Create and add a view reference
```

### .deriveLineColor
Get/set whether to derive the line color from the fill color of a visual object.

Example:

```js
diagramObject.deriveLineColor = true;
diagramObject.deriveLineColor = false;
```

### .figureType
Get/set the figure type for of a visual object. This applies to ArchiMate element diagram objects that support two different figure types.

Permitted values are 0 and 1.
```js
var type = object.figureType();
var type = object.figureType; 
object.figureType = 1;
object.setFigureType(0);
```

### .fillColor
Get/set the fill color for a visual object. Does not apply to connections. Setting to null sets as user's default color.

```js
diagramObject.fillColor = "#ff0000"; // Sets fill color to red
diagramObject.fillColor = "#00ff00"; // Sets fill color to green
diagramObject.fillColor = null; // Sets fill color to default color.
```

### .fontColor
Get/set the font color. A null value sets to default.

```js
diagramObject.fontColor = "#ff0000"; // Sets font color to red
diagramObject.fontColor = "#00ff00"; // Sets font color to green
diagramObject.fontColor = null; // Sets font color to default color.
```

### .fontName
Get/set the font name.

```js
diagramObject.fontName= "Arial";
```

### .fontSize
Get/set the font size (height).

```js
diagramObject.fontSize = 12;
```

### .fontStyle
Get/set the font style (normal, bold, italic, bolditalic).

```js
diagramObject.fontStyle = "normal";
diagramObject.fontStyle = "bold";
diagramObject.fontStyle = "italic";
diagramObject.fontStyle = "bolditalic";
```

### .iconColor
Get/set the color of the ArchiMate icon in the top-right corner of an ArchiMate object.

A null value or empty string sets to default color.

```js
diagramObject.iconColor = "#ff0000"; // Sets icon color to red
diagramObject.iconColor = "#00ff00"; // Sets icon color to green
diagramObject.iconColor = ""; // Sets icon color to default color.
```

### .image

Get/set the image for the visual object (does not apply to connections).

If the object is an ArchiMate element, the image will only display if the value of `.imageSource` is set to `IMAGE_SOURCE.CUSTOM`.

Example:

```js
// Load an image and assign it to an ArchiMate element
object.imageSource = IMAGE_SOURCE.CUSTOM;
object.image = model.createImage("path_to/cat.png");

// Use an image from another object in the same model and assign it to another object
object.imageSource = IMAGE_SOURCE.CUSTOM; // Only needed if this is an ArchiMate object
object.image = anotherObject.image;

// Load an image and assign it to a Note or Group
object.image = model.createImage("path_to/cat.png");
```

### .imageSource

Get/set the type of image source type for ArchiMate elements (does not apply to connections). This does not apply to Notes and Groups.

Allowed values are defined as constants:

```
IMAGE_SOURCE.SPECIALIZATION (value of 0)
IMAGE_SOURCE.CUSTOM (value of 1)
```

Example:

`archimateDiagramObject.imageSource = IMAGE_SOURCE.CUSTOM;`


### .imagePosition

Get/set the image position for visual object (does not apply to connections).

Allowed values are defined as constants:

```
IMAGE_POSITION.TOP_LEFT (value of 0)
IMAGE_POSITION.TOP_CENTRE (value of 1)
IMAGE_POSITION.TOP_RIGHT (value of 2)
IMAGE_POSITION.MIDDLE_LEFT (value of 3)
IMAGE_POSITION.MIDDLE_CENTRE (value of 4)
IMAGE_POSITION.MIDDLE_RIGHT (value of 5)
IMAGE_POSITION.BOTTOM_LEFT (value of 6)
IMAGE_POSITION.BOTTOM_CENTRE (value of 7)
IMAGE_POSITION.BOTTOM_RIGHT (value of 8)
IMAGE_POSITION.FILL (value of 9)
```

Example:

`diagramObject.imagePosition = IMAGE_POSITION.FILL;`

### .gradient

Get/set the gradient for a visual object (does not apply to connections).

Allowed values are defined as constants:

```
GRADIENT.NONE (value of -1)
GRADIENT.TOP (value of 0)
GRADIENT.LEFT (value of 1)
GRADIENT.RIGHT (value of 2)
GRADIENT.BOTTOM (value of 3)
```

Example:

`diagramObject.gradient = GRADIENT.TOP;`

### .labelExpression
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
Returns the calculated value of a visual object, connection, or folder's label expression.

```js
var labelValue = object.getLabelValue();
var labelValue = object.labelValue;
var labelValue = object.attr("label-value");
```

### .lineColor
Get/set the line color of a visual object or connection. If preference for line color derived from fill color is set, this has no effect. A null value sets to default.

```js
diagramObject.lineColor = "#ff0000"; // Sets line color to red
diagramConnection.lineColor = "#00ff00"; // Sets line color to green
diagramObject.lineColor = null; // Sets line color to default color.
```

### .lineWidth
Get/set the line width of a visual object or connection.

```js
connection.lineWidth = 1; // Sets line width to normal
connection.lineWidth = 2; // Sets line width to medium
connection.lineWidth = 3; // Sets line width to heavy
```

### .opacity
Get/set the opacity of a visual object. Does nothing on connections. Value range 0-255.

```js
diagramObject.opacity = 100; // Sets opacity to half
```

### .outlineOpacity
Get/set the outline opacity of a visual object. Does nothing on connections. Value range 0-255.

```js
diagramObject.outlineOpacity = 100; // Sets outline opacity to half
```

### .refView
Get the referenced View of a View reference object. Applies only to a View reference object.

```js
var view = viewRef.refView;
```

### .showIcon

Get/set whether to show the small icon for an ArchiMate object or View Reference.

Allowed values are defined as constants:

```
SHOW_ICON.IF_NO_IMAGE (value of 0)
SHOW_ICON.ALWAYS (value of 1)
SHOW_ICON.NEVER (value of 2)
```

Example:

`diagramObject.showIcon = SHOW_ICON.NEVER;`


### .text
Get/set the text for a Note object.
```js
var note = archimateView.createObject("note", 10, 200, 150, 200);
note.setText("This is a note.");
console.log(note.text);
```

### .textAlignment
Get/set the text alignment for a visual object or connection.

Allowed values are defined as constants:

```
TEXT_ALIGNMENT.LEFT (value of 1)
TEXT_ALIGNMENT.CENTER (value of 2)
TEXT_ALIGNMENT.RIGHT (value of 4)
```

```js
diagramObject.textAlignment = TEXT_ALIGNMENT.LEFT;
connection.textAlignment = TEXT_ALIGNMENT.CENTER;
```

### .textPosition
Get/set the text position for a visual object or connection.

Allowed values for objects are defined as constants:

```
TEXT_POSITION.TOP (value of 0)
TEXT_POSITION.CENTER (value of 1)
TEXT_POSITION.BOTTOM (value of 2)
```

```js
diagramObject.textPosition = TEXT_POSITION.CENTER;
```

Allowed values for connections are defined as constants:

```
CONNECTION_TEXT_POSITION.SOURCE (value of 0)
CONNECTION_TEXT_POSITION.MIDDLE (value of 1)
CONNECTION_TEXT_POSITION.TARGET (value of 2)
```

Example:

```js
connection.textPosition = CONNECTION_TEXT_POSITION.TARGET;
```

### .view
Get the view that contains this visual object or connection.
```js
var view = object.view; // => given that object is a View Object, return the containing View
var view = connection.view; // => given that connection is a View Connection, return the containing View
```

## Visual Connections
> Attributes and methods described in this section are available only on Diagram Connections

### .addRelativeBendpoint()

Add a bendpoint to a relative position on a connection at index position.

```js
connection.addRelativeBendpoint(bendpoint, index)
```

Example:

```js
// New bendpoint 1
var bp1 = {
    startX: 200,
    startY: 200,
    endX: 10,
    endY: 10
}

// New bendpoint 2
var bp2 = {
    startX: 100,
    startY: 100,
    endX: 20,
    endY: 30
}

// Select the first connection in an opened View
var connection = selection.filter("relationship").first();

// Add bendpoints at index positions
connection.addRelativeBendpoint(bp1, 0);
connection.addRelativeBendpoint(bp2, 1);
```

### .deleteAllBendpoints()

Delete all bendpoints on a connection.

```js
connection.deleteAllBendpoints()
```

### .deleteBendpoint()

Delete a bendpoint at index position on a connection.

```js
connection.deleteBendpoint(index);
```

Throws an `ArchiScriptException` if index position is out of bounds.

### .labelVisible

Get/set the visibility of a connection label.

```js
connection.labelVisible = false;
var isVisible = connection.labelVisible;
```

### .relativeBendpoints

Get the relative bendpoint positions of a connection.

Returns an array list of bendpoints in this format:

```
endY:
endX:
startY:
startX:
```

```js
connection.relativeBendpoints
```

Example:

```js
var bendpoints = connection.getRelativeBendpoints();
var bendpoints = connection.relativeBendpoints;
```

### .setRelativeBendpoint()

Set a connection's existing bendpoint to a new position.

```js
connection.setRelativeBendpoint(bendpoint, index)
```

Example:

```js
// New bendpoint position
var bp = {
    startX: 200,
    startY: 200,
    endX: 10,
    endY: 10
}

// Select a connection which has some bendpoints
var connection = ...;

// Set the bendpoint at index position 0 to new bendpoint
// Will throw an exception if index is out of range
connection.setRelativeBendpoint(bp, 0);
```

### <a id="sourceConnection"></a> .source
Get the source of a Connection.

```js
connection.source // => return the diagram object/connection which is the source of the connection
```

### .style
Set the style of a non-ArchiMate Connection.

```js
connection.style = styleBits;
```

Allowed values are defined as constants and can be OR'd together with the `|` operator:

```
CONNECTION_STYLE.LINE_SOLID (value of 0)
CONNECTION_STYLE.ARROW_FILL_TARGET (value of 1)
CONNECTION_STYLE.LINE_DASHED (value of 2)
CONNECTION_STYLE.LINE_DOTTED (value of 4)
CONNECTION_STYLE.ARROW_NONE (value of 0)
CONNECTION_STYLE.ARROW_FILL_SOURCE (value of 8)
CONNECTION_STYLE.ARROW_HOLLOW_TARGET (value of 16)
CONNECTION_STYLE.ARROW_HOLLOW_SOURCE (value of 32)
CONNECTION_STYLE.ARROW_LINE_TARGET (value of 64)
CONNECTION_STYLE.ARROW_LINE_SOURCE (value of 128)
```

Example:

```js
connection.style = CONNECTION_STYLE.LINE_DASHED | CONNECTION_STYLE.ARROW_HOLLOW_SOURCE | CONNECTION_STYLE.ARROW_FILL_TARGET;
```


### <a id="targetConnection"></a> .target
Get the target of a Connection.

```js
connection.target // => return the diagram object/connection which is the target of the connection
```
