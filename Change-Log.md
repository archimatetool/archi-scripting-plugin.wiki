### Version 0.3.0 (beta 3) - July 23 2018
- Add new examples to premium content
- Add Model#createArchimateView()
- Add Model#createSketchView()
- Add Model#createCanvasView()
- getType() now returns kebab-case class name
- Relationship setSource() and setTarget() now updates all view instances of connections
- Rename Model#addElement() and Model#addRelationship() to Model#createElement() and Model#createRelationship()
- Added Folder#add(concept) and Folder#createFolder(name)
- Rename DiagramComponent#getDiagramModel() to DiagramComponent#getView()
- Console.log() can print JavaScript map-type objects (example - "{x:10 y:20}")
- Use a map of options (scale, margin) for $.model#renderViewAsBase64()
- Show script name in Undo/Redo menu
- Scripts Manager sorts properly alphabetically on Linux


### Version 0.2.0 (beta 2) - July 12 2018

- Add new examples to premium content
- Rename getArchimateConcept() to getConcept()
- Add diagram object and connection get/set functions: fontColor, fontName, fontSize, fontStyle, lineColor, lineWidth, fillColor. These are now camel case and can be used in attr() functions.
- Add set/get bounds function to view objects and use a JS object for x, y, width, height
- Add $.model.renderViewAsBase64(view, format, options) function
- Simplify Browser object API
- Add options to prompt and file dialogs
- Fix drag and drop not working at top level in Scripts Manager


### Version 0.1.0 (beta 1) - July 2 2018

- First beta release