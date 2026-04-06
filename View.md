> [!NOTE]
> Methods described in this section are are available only on Views - ArchiMate, Sketch and Canvas Views.

## Contents
[.add(element)](#addelement)  
[.add(relationship)](#addrelationship)  
[.add(object)](#addobject)  
[.connectionRouter()](#connectionRouter)  
[.createConnection()](#createconnection)  
[.createObject()](#createobject)  
[.createViewReference()](#createviewreference)  
[.duplicate()](#duplicate)  
[.isAllowedConceptForViewpoint()](#isAllowedConceptForViewpoint)  
[.openInUI()](#openInUI)  
[.viewpoint](#viewpoint)  

---

### .add(element)
Create and return a new diagram object referencing an ArchiMate element with given bounds.

This method only applies to ArchiMate Views.

`element` is an existing ArchiMate element.

`autoNest` optional boolean parameter. If true the diagram object will be nested inside of any existing diagram object whose bounds surrounds the new object's bounds.

Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

```js
add(element, x, y, width, height)
add(element, x, y, width, height, autoNest)
```

Example:

```js
var object= archimateView.add(businessActor, 10, 200, 150, 75);
var object= archimateView.add(businessRole, 10, 200, -1, -1, true);
```

### .add(relationship)
Create and return a new visual object referencing an ArchiMate relationship.

`relationship` is an existing ArchiMate relationship.

```js
add(relationship, sourceDiagramComponent, targetDiagramComponent)
```

Example:

```js
var object1 = archimateView.add(actor, 10, 10, 150, 70);
var object2 = archimateView.add(role, 200, 10, 150, 70);
var connection = archimateView.add(relationship, object1, object2);
```

### <a id="addobject"></a> .add(object)
_Since 1.10_

Add an existing visual object to this View at position x, y. This is effectively a "move" command. 

`object` is an existing visual object in the same View as the target but is a child of a visual object. For example, a visual object inside of a Group object.

```js
add(object, x, y) 
```

Example:

```js
// Find a View in the current model
var view = $("view").filter(".Default View").first();
// Get the object to move. This is a child in another object.
var object = $(view).find(".Object Name").first();
// Move it to the View at x,y position
view.add(object, 10, 30);

```

### .connectionRouter
_Since 1.11_

Get/set the connection router of a View.

Allowed values for are defined as constants:

```
CONNECTION_ROUTER.BENDPOINT (value of 0)
CONNECTION_ROUTER.MANHATTAN (value of 1)
```

Example:

```js
view.connectionRouter = CONNECTION_ROUTER.MANHATTAN;
routerValue = view.connectionRouter
```

### .createConnection()
Create and return a new non-ArchiMate connection between two objects in a View.

```js
createConnection(source, target);
```

`source` - the source object

`target` - the target object

Connections can not be created between two ArchiMate objects.

Example:

```js
var selectedView = $('view').get(0); // Get first view in the model
var note = selectedView.createObject("diagram-model-note", 10, 200, -1, -1); // Add a note
var group = selectedView.createObject("diagram-model-group", 10, 300, -1, -1); // Add a group
var connection = selectedView.createConnection(note, group); // Create and add a connection
connection.name = "My Connection"; // Give it a name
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

### .createViewReference()
Create and return a new View reference object with given bounds.

`view` is an existing View (diagram model)

`autoNest` optional boolean parameter. If true the diagram object will be nested inside of any existing diagram object whose bounds surrounds the new object's bounds.

Setting width or height to -1 uses the default width and height as set in Archi's Preferences.

```js
createViewReference(view, x, y, width, height)
createViewReference(view, x, y, width, height, autoNest)
```

Example:

```js
var view1 = $('view').get(0); // Get first view in the model
var view2 = $('view').get(1); // Get next view in the model
var viewRef = view1.createViewReference(view2, 10, 10, 200, 55); // Create and add a view reference
```

### .duplicate()
_Since 1.8_

Duplicate (copy) a View and place the duplicate in the same or a target folder.

```js
// Duplicate View into the same folder
view.duplicate();
// Duplicate View into the target folder
view.duplicate(folder);
```

Note that the target folder must be in the main "Views" folder and in the same model.

Example:

```js
// Create a new folder called "Copied" in the "Views" folder
var viewsFolder = $("folder.Views").first();
var newFolder = viewsFolder.createFolder("Copied");
// Duplicate a given View into the new folder
view.duplicate(newFolder);
```

### .isAllowedConceptForViewpoint()

```js
archimateView.isAllowedConceptForViewpoint(conceptName)
```

Return true if the given concept is allowed in the current Viewpoint of an ArchiMate View.

Example:

```js
var isallowed = archimateView.isAllowedConceptForViewpoint("business-actor"));
```

### .openInUI()
Open the given View in the UI. If the View's model is not currently open in the UI, it is opened before the View is opened.

```js
theView.openInUI();
```

### .viewpoint
Get/set the Viewpoint of an ArchiMate View.

Allowed viewpoint identifier strings that can be set:

```
application_cooperation
application_usage
business_process_cooperation
capability
goal_realization
implementation_deployment
implementation_migration
information_structure
layered
migration
motivation
organization
outcome_realization
physical
product
project
requirements_realization
resource
service_realization
stakeholder
strategy
technology
technology_usage
```

Setting the viewpoint identifier to the empty string "" sets it to no viewpoint.

The returned viewpoint JS object consists of the viewpoint ID and the human readable name.

Example:

```js
archimateView.viewpoint = "implementation_deployment";
var vp = archimateView.viewpoint;
var id = vp.id;
var name = vp.name;
```
