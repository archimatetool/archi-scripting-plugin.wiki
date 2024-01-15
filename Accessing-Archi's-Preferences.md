## Introduction

This page shows how to access Archi's internal Preference Store in order to query and set various preferences.

Please note that this is not an official API and some constants may change.

For a list of preference constants please refer to the [IPreferenceConstants](https://github.com/archimatetool/archi/blob/master/com.archimatetool.editor/src/com/archimatetool/editor/preferences/IPreferenceConstants.java) class.

## jArchi examples

### Getting and setting the default grid size

```java
// Get Archi's Preference Store
const archiPrefs = Java.type('com.archimatetool.editor.ArchiPlugin').INSTANCE.preferenceStore;

// Get current value of gridSize
var gridSize = archiPrefs.getInt('gridSize');
console.log('gridSize: ' + gridSize);

// Get default value of gridSize
var defaultGridSize = archiPrefs.getDefaultInt('gridSize');
console.log('default gridSize: ' + defaultGridSize);

// Set value of gridSize
archiPrefs.setValue('gridSize', 16);
console.log('gridSize: ' + archiPrefs.getInt('gridSize'));
```
