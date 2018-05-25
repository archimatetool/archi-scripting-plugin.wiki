# /!\ WORK IN PROGRESS 

*jArchi is the API used inside the Archi script plugin to access and manipulate ArchiMate models. jArchi has been inspired by jQuery.*

Some script snippets assume that you run them on [Archisurance.archimate](https://raw.githubusercontent.com/archimatetool/ArchiModels/a9ea4bdf8b7f2fd853fc63f66a045eddaf0fc9b3/Archisurance/Archisurance.archimate).

In this documentation, "object" is used for any type  of information (ArchiMate concept or view, but also Canvas, Folders...).

## Overview
### Selectors
#### $(), jArchi()
This is the main selector method for jArchi. It returns an actionable collection of objects.
```js
$(selector) // => collection
$(collection) // => self
```
|   |   |   |   |
| - | - | - | - |
| ["._name_"](#name-selector-name) | ["_type_"](#object-selector-type) | ["#_id_"](#id-selector-id) | ["*"](#all-selector-) |
| ["concepts"](#concepts-selector-concepts) | ["elements"](#elements-selector-elements) | ["relationships"](#relationships-selector-relationships) | ["views"](#views-selector-views) |

### Collection Methods
These methods are available once you create a collection with `$()` and are called like so:
```js
$(element).addClass(className) // => collection
```
| Attributes | Collection | Manipulation | Traversal |
| ---------- | ---------- | ------------ | --------- |
| [.attr()](#attr) | | | [.children()](#children) |
| [.id](#id) | | | [.find()](#find) |
| [.name](#name) | | | |
| [.documentation](#documentation) | | | |
| [.prop()](#prop) | | | |
| [.removeProp()](#removeprop) | | | |

### Utilities
| Type Checking | Utilities |
| ------------- | --------- |
| [$.isConcept()](#isconcept) | [$.each()](#each) |
| [$.isElement()](#iselement) |  |
| [$.isRelationship()](#isrelationship) |  |
| [$.isFolder()](#isfolder) |  |
| [$.isView()](#isview) | |
| [$.isCanvas()](#iscanvas) | |

## Documentation
### Selectors
#### Name Selector (".name")
Select all objects with the given name.
````js
$(".Phone") // => collection containing all objects having the name 'phone'
````

#### Object Selector ("type")
Select all objects with the given type.
````js
$("BusinessObject") // => collection containing all Business Objects
````

#### ID Selector ("#id")
Select a single element with the given id.
````js
$("#477") // => in Archisurance.archimate, 'Maintaining Customer Relations' Business Function
````

#### All Selector ("*")
Select all objects.
````js
$("*") // => in Archisurance.archimate, collection containing 313 objects
````

#### Concepts Selector ("concepts")
Select all ArchiMate concepts.
````js
$("concepts") // => collection
````

#### Elements Selector ("elements")
Select all ArchiMate elements.
````js
$("elements") // => collection
````

#### Relationships Selector ("relationships")
Select all ArchiMate relationships.
````js
$("relationships") // => collection
````

#### Views Selector ("views")
Select all views (ArchiMate, Sketch, Canvas).
````js
$("views") // => collection
````

----
### Collection Methods
#### .attr()
Get the value of an attribute for the first object in the set of matched object or set one or more attributes for every matched object.
````js
$(element).attr(attrName) // => AttributeValue
$(element).attr(attrName, attrValue) // => updated collection
````

#### .id
Get the id for the first object in the set of matched object.
````js
$(element).id // => AttributeValue
````

#### .name
Get the name for the first object in the set of matched object.
````js
$(element).name // => AttributeValue
````

#### .documentation
Get the documentation for the first object in the set of matched object.
````js
$(element).documentation // => AttributeValue
````

#### .prop()
If no arguments are provided, return the list of properties' key for the first object in the collection.
Return a property value of the first object in the collection when just property is supplied. If multiple properties exist with the same key, then return only the first one (duplicate=false, which is the default) or an array with all values (duplicate=true)
Sets a property for every objects when property and value are supplied. Property is updated if it already exists (duplicate=false, which is the default) or added anyway (duplicate=true).
````js
$(element).prop() //=> properties' key for the first object
$(element).prop(propName) // => property value (first one if multiple entries)
$(element).prop(propName, false) // => property value (first one if multiple entries)
$(element).prop(propName, true) // => property value (array if multiple entries)
$(element).prop(propName, propValue) // => updated collection with property added (if it did not exist) or updated (if it existed)
$(element).prop(propName, propValue, false) // => updated collection with property added (if it not existed) or updated (if it existed)
$(element).prop(propName, propValue, true) // => updated collection with property added (even if it existed)
````

#### .removeProp()
Removes property from collection elements.
````js
$(element).removeProp(propName) // => all instances of propName are removed
$(element).removeProp(propName, propValue) // => properties are removed if value matches propValue
````

#### .children()
Get the children of each object in the set of matched objects, optionally filtered by a selector.
````js
$(element).children() // => collection of all children
$(element).children(selector) // => collection of children that match the selector
````

#### .find()
Get the descendants of each object in the set of matched objects, optionally filtered by a selector.
````js
$(element).find() // => collection of all descendants
$(element).find(selector) // => collection of descendants that match the selector
````

----
### Utilities

