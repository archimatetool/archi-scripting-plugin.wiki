> [!NOTE]
> Attributes and methods described in this section are available only on [[Visual Objects and Connections|jArchi-API-Overview#anatomy-of-a-model-in-archi]] (i.e., boxes and connections that appear on a diagram and inherit from DiagramModelObject and DiagramModelConnection).
>
> Some attributes and methods apply only to Visual Objects, not Visual Connections
>
> Colors are coded as hex triplet (red, green, blue) with a leading hash. For example red is coded as "#ff0000".

## Contents
[.add(element)](#addelement)  
[.add(object)](#addobject)  
[.borderType](#bordertype)  
[.bounds](#bounds)  
[.bringForward()](#bringForward)  
[.bringToFront()](#bringToFront)  
[.concept](#concept)  
[.createObject()](#createobject)  
[.createViewReference()](#createviewreference)  
[.delete(false)](#delete)  
[.deriveLineColor](#deriveLineColor)  
[.figureType](#figuretype)  
[.fillColor](#fillcolor)  
[.fontColor](#fontcolor)  
[.fontName](#fontname)  
[.fontSize](#fontsize)  
[.fontStyle](#fontstyle)  
[.gradient](#gradient)  
[.iconColor](#iconColor)  
[.image](#image)  
[.imageSource](#imageSource)  
[.imagePosition](#imagePosition)  
[.index](#index)  
[.labelExpression](#labelexpression)  
[.labelValue](#labelvalue)  
[.lineColor](#linecolor)  
[.lineStyle](#linestyle)  
[.lineWidth](#linewidth)  
[.opacity](#opacity)  
[.outlineOpacity](#outlineopacity)  
[.refView](#refView)  
[.sendBackward()](#sendBackward)  
[.sendToBack()](#sendToBack)  
[.showIcon](#showIcon)  
[.specialization](#specialization)  
[.text](#text)  
[.textAlignment](#textalignment)  
[.textPosition](#textposition)  
[.view](#view)  

---

### <a id="addelement"></a> .add(element)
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

### <a id="addobject"></a> .add(object)
_Since 1.10_

Add an existing visual object to a parent visual object at position x, y. The x, y position is relative to the target parent object's bounds. This is effectively a "move" command. 

`object` is an existing visual object in the same View as the target object but is a child of another visual object or the View itself.

```js
add(object, x, y) 
```

Example:

```js
// Find a View in the current model
var view = $("view").filter(".Default View").first();
// Get a parent object in the View
var parent = $(view).find(".Target Name").first();
// Get the object to move
var object = $(view).find(".Object Name").first();
// Move it to new parent at x,y position relative to parent
parent.add(object, 10, 30);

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

### <a id="bringForward"></a> .bringForward()
_Since 1.7_

Change the z-order of a visual object so that it is brought forward.

```js
diagramObject.bringForward();
```

### <a id="bringToFront"></a> .bringToFront()
_Since 1.7_

Change the z-order of a visual object so that it is brought to the front.

```js
diagramObject.bringToFront();
```

### .concept
Get the ArchiMate concept related to a visual object or connection.
```js
var concept = object.concept; // => given that object is a View Object, return the related ArchiMate concept
var concept = connection.concept; // => given that connection is a View Connection, return the related ArchiMate concept
```

### .createObject()
Create and return a new visual object of type with given bounds.

`type` can be one of `diagram-model-note`, `diagram-model-group` or `diagram-model-legend` (since 1.12)

`autoNest` optional boolean parameter. If true the diagram object will be nested inside of any existing diagram object whose bounds surrounds the new object's bounds.

Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

```js
createObject(type, x, y, width, height)
createObject(type, x, y, width, height, autoNest)
```

#### Legend options
_Since 1.12_

When creating a Legend with type `diagram-model-legend` the following options can be set:

- `showElements` Whether or not to show Elements in the Legend. Values are `true`, `false`. The default is `true`.
- `showRelations` Whether or not to show Relations in the Legend. Values are `true`, `false`. The default is `true`.
- `showSpecializationElements` Whether or not to show Specialized Elements. Values are `true`, `false`. The default is `true`.
- `showSpecializationRelations` Whether or not to show Specialized Relations. Values are `true`, `false`. The default is `true`.
- `rows` Number of rows to display. Integer values between 1 and 100. The default is 15 or as set in user preferences.
- `offset` Optional pixel offset to use between columns. Integer values between -200 and 200. The default is 0.
- `color` Color scheme to use. 0 = no colors, 1 = core colors, 2 = user colors. Default is 1 or as set in user preferences. 
- `sort` Sort scheme to use. 0 = sort by name, 1 = sort by category. Default is 1 or as set in user preferences. 

Example:

```js
// Create a Note and set text
var note = archimateView.createObject("diagram-model-note", 10, 200, 200, 100, true);
note.setText("This is a note.\n\nHello World!");

// Create a Group
var group = archimateView.createObject("diagram-model-group", 10, 200, -1, -1);

// Create a Legend and set options (since 1.12)
var legend = view.createObject("diagram-model-legend", 10, 200, -1, -1);
legend.options = {showElements: false, showSpecializationElements: false, rows: 10, offset: -20, color: 2, sort: 1};

```

### <a id="createviewreference"></a> .createViewReference()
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

### <a id="delete"></a> .delete(false)
_Since 1.8_

Delete a visual object but keep its child objects. Child objects are reparented to the object's parent and maintain their relative sizes and positions.

If the argument is set to `true` this is equivalent to calling [[delete()|All-Objects#delete]] on the object.

Example:

```js
diagramObject.delete(false);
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

If the fill color is null, the user's default fill color will be returned (since version 1.11)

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

### .index
_Since 1.7_

Get/set the z-position index of a visual object. A value of `-1` is equivalent to "Bring to Front".

An exception is thrown if index is greater than the count of sibling objects.

```js
// get current index position of object
var indexPos = diagramObject.index;
// set new index position
diagramObject.index = 1;
// this is equivalent to "Send to Back"
diagramObject.index = 0;
// this is equivalent to "Bring to Front"
diagramObject.index = -1;
// this is equivalent to "Send Backward"
diagramObject.index--;
// this is equivalent to "Bring Forward"
diagramObject.index++; 
```

### .labelExpression
See [[.labelExpression|Shared-Methods#labelexpression]]  

### .labelValue
See [[.labelValue|Shared-Methods#labelValue]]  

### .lineColor
Get/set the line color of a visual object or connection. If preference for line color derived from fill color is set, this has no effect. A null value sets to default.

```js
diagramObject.lineColor = "#ff0000"; // Sets line color to red
diagramConnection.lineColor = "#00ff00"; // Sets line color to green
diagramObject.lineColor = null; // Sets line color to default color.
```

### .lineStyle
_Since 1.8_

Get/set the line style of a visual object.

```js
var lineStyle = diagramObject.lineStyle;
diagramObject.lineStyle = LINE_STYLE.DASHED;
```

Allowed values are defined as constants:

```
LINE_STYLE.SOLID (value of 0)
LINE_STYLE.DASHED (value of 1)
LINE_STYLE.DOTTED (value of 2)
LINE_STYLE.NONE (value of 3)
```

### .lineWidth
Get/set the line width of a visual object or connection.

```js
diagramObject.lineWidth = 1; // Sets line width to normal
diagramObject.lineWidth = 2; // Sets line width to medium
diagramConnection.lineWidth = 3; // Sets line width to heavy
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

### <a id="sendBackward"></a> .sendBackward()
_Since 1.7_

Change the z-order of a visual object so that it is sent backward.

```js
diagramObject.sendBackward();
```

### <a id="sendToBack"></a> .sendToBack()
_Since 1.7_

Change the z-order of a visual object so that it is sent to the back.

```js
diagramObject.sendToBack();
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

### .specialization
See [[.specialization|Elements#specialization]]

### .text
Get/set the text for a Note object.
```js
var note = archimateView.createObject("note", 10, 200, 150, 200);
note.text = "This is a note";
// or note.setText("This is a note");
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
