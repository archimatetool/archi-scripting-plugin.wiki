>jArchi is the API used inside the Archi script plugin to access and manipulate ArchiMate models. See [[this page|jArchi-API-Overview]] for an overview.
>Some script snippets assume that you run them on [Archisurance.archimate](https://raw.githubusercontent.com/archimatetool/ArchiModels/a9ea4bdf8b7f2fd853fc63f66a045eddaf0fc9b3/Archisurance/Archisurance.archimate).
>In this documentation, "object" is used for any type  of information (ArchiMate concept or view, but also Canvas, Folders...).


## Table of contents
* [jArchi Collection](#jarchi-collection)
  * [Selectors](#selectors)
  * [Collection Methods](#collection-methods)

    |  Traversing              | Navigation                   | Filtering            | Properties &<br> Attributes  | Model | Utils          |
    | ------------------------ | ---------------------------- | -------------------- | ---------------------------- | - | ---------------------- |
    | [.find()](#find)         | [.rels()](#rels)             | [.filter()](#filter) | [.attr()](#attr)             |   | [.each()](#each)       |
    | [.children()](#children) | [.inRels()](#inrels)         | [.not()](#not)       | [.prop()](#prop)             |   | [.clone()](#clone)     |
    | [.parent()](#parent)     | [.outRels()](#outrels)       | [.add()](#add)       | [.removeProp()](#removeprop) |   | [.first()](#first)     |
    | [.parents()](#parents)   | [.ends()](#ends)             |                      |                              |   | [.get()](#get)         |
    | [.add()](#add)   |       | [.sourceEnds()](#sourceends) |                      |                              |   | [.isEmpty()](#isempty) |
    |                          | [.targetEnds()](#targetends) |                      |                              |   | [.size()](#size)       |

* [jArchi Object](#jarchi-object)
  * Properties & Attributes
  * Utils

---
# jArchi Collection
## Selectors
#### $(), jArchi()
This is the main selector method for jArchi. It returns an actionable collection of objects.
```js
$(selector) // => collection
$(collection) // => self
```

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

## Collection Methods
These methods are available once you create a collection with `$()` and are called like so:
```js
collection.addClass(className) // => collection
```

### Traversing
#### .find()
Get the descendants of each object in the set of matched objects, optionally filtered by a selector.
````js
collection.find() // => collection of all descendants
collection.find(selector) // => collection of descendants that match the selector
````

#### .children()
Get the children of each object in the set of matched objects, optionally filtered by a selector.
````js
collection.children() // => collection of all children
collection.children(selector) // => collection of children that match the selector
````

#### .parent()
Get the parent of each object in the set of matched objects, optionally filtered by a selector.
````js
collection.parent() // => collection of parents
collection.parent(selector) // => collection of parents that match the selector
````

#### .parents()
Get the ancestors of each object in the set of matched objects, optionally filtered by a selector.
````js
collection.parents() // => collection of ancestors
collection.parents(selector) // => collection of ancestors that match the selector
````

#### .add()
Create a new jArchi Collection with objects added to the set of matched objects.
````js
collection.add(selector) //=> collection
````

### Navigation
#### .rels()
Get the relationships that start or end at each concept in the set of matched objects, optionally filtered by a selector.
````js
collection.rels() // => collection of relationships
collection.rels(selector) // => collection of relationships that match the selector
````

#### .inRels()
Get the (incoming) relationships that end at each concept in the set of matched objects, optionally filtered by a selector.
````js
collection.inRels() // => collection of relationships
collection.inRels(selector) // => collection of relationships that match the selector
````

#### .outRels()
Get the (outgoing) relationships that start at each concept in the set of matched objects, optionally filtered by a selector.
````js
collection.ourRels() // => collection of relationships
collection.outRels(selector) // => collection of relationships that match the selector
````

#### .ends()
Get the concepts that are the targets or the sources of each relationship in the set of matched objects, optionally filtered by a selector.
````js
collection.ends() // => collection of concepts
collection.ends(selector) // => collection of concepts that match the selector
````

#### .sourceEnds()
Get the concepts that are the sources of each relationship in the set of matched objects, optionally filtered by a selector.
````js
collection.sourceEnds() // => collection of concepts
collection.sourceEnds(selector) // => collection of concepts that match the selector
````

#### .targetEnds()
Get the concepts that are the targets of each relationship in the set of matched objects, optionally filtered by a selector.
````js
collection.targetEnds() // => collection of concepts
collection.targetEnds(selector) // => collection of concepts that match the selector
````

### Filtering
#### .filter()
Reduce the set of matched elements to those that match the selector.
````js
collection.filter(selector) // => collection of concepts that match the selector
````

#### .not()
Remove elements from the set of matched elements.
````js
collection.not(selector) // => collection of concepts that don't match the selector
````

#### .has()
Reduce the set of matched elements to those that have a descendant that matches the selector.
````js
collection.has(selector) // => collection of concepts
````

### Properties & Attributes
#### .attr()
Get the value of an attribute for the first object in the set of matched object or set one or more attributes for every matched object.
````js
collection.attr(attrName) // => AttributeValue
collection.attr(attrName, attrValue) // => updated collection
````

#### .prop()
If no arguments are provided, return the list of properties' key for the first object in the collection.
Return a property value of the first object in the collection when just property is supplied. If multiple properties exist with the same key, then return only the first one (duplicate=false, which is the default) or an array with all values (duplicate=true)
Sets a property for every objects when property and value are supplied. Property is updated if it already exists (duplicate=false, which is the default) or added anyway (duplicate=true).
````js
collection.prop() //=> properties' key for the first object
collection.prop(propName) // => property value (first one if multiple entries)
collection.prop(propName, false) // => property value (first one if multiple entries)
collection.prop(propName, true) // => property value (array if multiple entries)
collection.prop(propName, propValue) // => updated collection with property added (if it did not exist) or updated (if it existed)
collection.prop(propName, propValue, false) // => updated collection with property added (if it not existed) or updated (if it existed)
collection.prop(propName, propValue, true) // => updated collection with property added (even if it existed)
````

#### .removeProp()
Removes property from collection elements.
````js
collection.removeProp(propName) // => all instances of propName are removed
collection.removeProp(propName, propValue) // => properties are removed if value matches propValue
````









----------------------------------
#### .id
Get the id for the first object in the set of matched object.
````js
collection.id // => AttributeValue
````

#### .name
Get the name for the first object in the set of matched object.
````js
collection.name // => AttributeValue
````

#### .documentation
Get the documentation for the first object in the set of matched object.
````js
collection.documentation // => AttributeValue
````