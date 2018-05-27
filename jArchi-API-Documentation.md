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
    |                          | [.sourceEnds()](#sourceends) |                      |                              |   | [.isEmpty()](#isempty) |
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
$(selector).addClass(className) // => collection
```

### Traversing
#### .find()
Get the descendants of each object in the set of matched objects, optionally filtered by a selector.
````js
$(selector).find() // => collection of all descendants
$(selector).find(selector) // => collection of descendants that match the selector
````

#### .children()
Get the children of each object in the set of matched objects, optionally filtered by a selector.
````js
$(selector).children() // => collection of all children
$(selector).children(selector) // => collection of children that match the selector
````

#### .parent()
Get the parent of each object in the set of matched objects, optionally filtered by a selector.
````js
$(selector).parent() // => collection of parents
$(selector).parent(selector) // => collection of parents that match the selector
````

#### .parents()
Get the ancestors of each object in the set of matched objects, optionally filtered by a selector.
````js
$(selector).parents() // => collection of ancestors
$(selector).parents(selector) // => collection of ancestors that match the selector
````

### Navigation
#### .rels()
Get the relationships that start or end at each objects in the set of matched objects, optionally filtered by a selector.
````js
$(selector).rels() // => collection of relationships
$(selector).rels(selector) // => collection of relationships that match the selector
````

#### .inRels()
Get the (incoming) relationships that end at each objects in the set of matched objects, optionally filtered by a selector.
````js
$(selector).inRels() // => collection of relationships
$(selector).inRels(selector) // => collection of relationships that match the selector
````

#### .outRels()
Get the (outgoing) relationships that start at each objects in the set of matched objects, optionally filtered by a selector.
````js
$(selector).ourRels() // => collection of relationships
$(selector).outRels(selector) // => collection of relationships that match the selector
````




#### .attr()
Get the value of an attribute for the first object in the set of matched object or set one or more attributes for every matched object.
````js
$(selector).attr(attrName) // => AttributeValue
$(selector).attr(attrName, attrValue) // => updated collection
````

#### .id
Get the id for the first object in the set of matched object.
````js
$(selector).id // => AttributeValue
````

#### .name
Get the name for the first object in the set of matched object.
````js
$(selector).name // => AttributeValue
````

#### .documentation
Get the documentation for the first object in the set of matched object.
````js
$(selector).documentation // => AttributeValue
````

#### .prop()
If no arguments are provided, return the list of properties' key for the first object in the collection.
Return a property value of the first object in the collection when just property is supplied. If multiple properties exist with the same key, then return only the first one (duplicate=false, which is the default) or an array with all values (duplicate=true)
Sets a property for every objects when property and value are supplied. Property is updated if it already exists (duplicate=false, which is the default) or added anyway (duplicate=true).
````js
$(selector).prop() //=> properties' key for the first object
$(selector).prop(propName) // => property value (first one if multiple entries)
$(selector).prop(propName, false) // => property value (first one if multiple entries)
$(selector).prop(propName, true) // => property value (array if multiple entries)
$(selector).prop(propName, propValue) // => updated collection with property added (if it did not exist) or updated (if it existed)
$(selector).prop(propName, propValue, false) // => updated collection with property added (if it not existed) or updated (if it existed)
$(selector).prop(propName, propValue, true) // => updated collection with property added (even if it existed)
````

#### .removeProp()
Removes property from collection elements.
````js
$(selector).removeProp(propName) // => all instances of propName are removed
$(selector).removeProp(propName, propValue) // => properties are removed if value matches propValue
````
