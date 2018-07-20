>Some script snippets assume that you run them on [Archisurance.archimate](https://raw.githubusercontent.com/archimatetool/ArchiModels/a9ea4bdf8b7f2fd853fc63f66a045eddaf0fc9b3/Archisurance/Archisurance.archimate).
>In this documentation, "object" is used for any type  of information (ArchiMate concept or view, but also Canvas, Folders...).

## Table of contents
* [Creating and Deleting ArchiMate Concepts](#creating-and-deleting-archimate-concepts)
* [Deleting Objects](#deleting-objects)

---
# Creating and Deleting ArchiMate Concepts

## Creating Elements and Junctions

Create and add a new element to its default folder in the model:

````js
model.addElement(element-type, name);
````

Create and add a new element to a given folder in the model:

````js
model.addElement(element-type, name, folder);
````


Use the kebab-case type of the element and provide a name. Examples:

````js
var actor = model.addElement("business-actor", "Oscar");
var role = model.addElement("business-role", "Cat");
var node = model.addElement("node", "Node");
var junction = model.addElement("junction", "");
````

## Creating Relationships

Create and add a new relationship to its default folder in the model:

````js
model.addRelationship(relationship-type, name, source, target);
````

Create and add a new relationshipto a given folder in the model:

````js
model.addRelationship(relationship-type, name, source, target, folder);
````

Use the kebab-case type of the relationship and provide a name (can be "") and the source and target components. Example:

````js
var actor = model.addElement("business-actor", "Oscar");
var role = model.addElement("business-role", "Cat");
var relationship = model.addRelationship("assignment-relationship", "Assigned to", actor, role);
````

# Deleting Objects

Elements, Relationships, Folders, and Views and their child diagram objects and connections can be deleted:

````js
object.delete();
````
Examples:

````js
element.delete();
relationship.delete();
folder.delete();
view.delete();
diagramElement.delete();
diagramConnection.delete();
````