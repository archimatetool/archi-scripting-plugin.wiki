>Some script snippets assume that you run them on [Archisurance.archimate](https://raw.githubusercontent.com/archimatetool/ArchiModels/a9ea4bdf8b7f2fd853fc63f66a045eddaf0fc9b3/Archisurance/Archisurance.archimate).
>In this documentation, "object" is used for any type  of information (ArchiMate concept or view, but also Canvas, Folders...).

The following functions work on the `$.model` global variable.

## Table of contents
* [.create()](#create)
* [.load()](#load)
* [.renderViewAsBase64()](#renderviewasbase64)

---

## .create()

Create a new model:

````js
var newModel = $.model.create("Test Model");
newModel.setAsCurrent(); // Set it to be the current model ("model")
````


## .load()

Load a model from file:

````js
var myModel = $.model.load("/path/test.archimate");
myModel.setAsCurrent(); // Set it to be the current model ("model")
model.openInUI(); // Open it in the UI (Models Tree)
````

## .renderViewAsBase64()
Get the image data encoded as Base64 from a View.

````js
view.
var bytes = $.model.renderViewAsBase64(view, "PNG");
````
