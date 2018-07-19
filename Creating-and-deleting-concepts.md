>Some script snippets assume that you run them on [Archisurance.archimate](https://raw.githubusercontent.com/archimatetool/ArchiModels/a9ea4bdf8b7f2fd853fc63f66a045eddaf0fc9b3/Archisurance/Archisurance.archimate).
>In this documentation, "object" is used for any type  of information (ArchiMate concept or view, but also Canvas, Folders...).

## Table of contents
* [Creating and deleting components](#creating-and-deleting-components)

---
# Creating and deleting components

## Creating elements and junctions
````js
var actor = model.addElement("business-actor", "Oscar");
var junction = model.addElement("junction", "");
````

## Creating relationships
````js
var actor = model.addElement("business-actor", "Oscar");
var role = model.addElement("business-role", "Cat");
var relationship = model.addRelationship("assignment-relationship", "Assigned to", actor, role);
````

## Deleting components

Elements, Relationships, Folders, and Views and their child diagram objects and connections can be deleted:

````js
element.delete();
relationship.delete();
folder.delete();
view.delete();
diagramElement.delete();
diagramConnection.delete();
````