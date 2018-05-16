The Archi scripting plugin allows you to write script using JavaScript and run them inside Archi (either through the GUI or using the command line). For those scripts to be useful, the ArchiMate model must be accessible through a set of objects, methods and functions. Those methods and functions are commonly refered to as an [API](https://en.wikipedia.org/wiki/Application_programming_interface) (Application Programming Interface).

### Archi Internal API
Archi already provides an API to manipulate the model. This API is based on [EMF](https://en.wikipedia.org/wiki/Eclipse_Modeling_Framework) (Eclipse Modelling Framework) and can be considered a low-level, internal API. There's absolutly nothing bad in using this API (and that's what Archi itself and all contributed plugins do), but this can be complex and error prone. In EMF, an object is called an EObject. In Archi, each and every classes inherit from EObject.

### jArchi API
To help people create powerful scripts quickly with no hassle, We have designed a higher level API that rely on the internal API but hides its complexity. We have named this API jArchi. The name has been inspired by [jQuery](http://jquery.com/), a very popular JavaScript library that does a similar job in simplifying usage of native [DOM API](https://en.wikipedia.org/wiki/Document_Object_Model) in browsers.

From within a script, jArchi API is used through the `jArchi()` function. Dollar symbol is an alias for this function, so `$(...)`is equivalent to `jArchi(...)`. jArchi function can be reffered to as a "wrapper" function since it effectively _wraps_ stuff inside an instance of an EObjectProxyCollection class.

When you call jArchi() you're creating a unique instance of EObjectProxyCollection that can be referenced and accessed like any other object in JavaScript:
````js
var foo = jArchi('BusinessObject.MyVerySpecificObject');
foo.description = 'Description of this BusinessObject has been changed through a script.';
````

In effect, an EObjectProxyCollection is simply a collection (an array) of EObject. From now on we'll use the "jArchi collection" as a synonym for EObjectProxyCollection.

### Mutator and accessor methods
