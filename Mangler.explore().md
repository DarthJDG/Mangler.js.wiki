Traverses all nested objects and arrays, calling a function for each key/value pair.

    Mangler.explore(object, callback, [path, [state]])

**object**
> Object or array to traverse.

**callback**
> Function to call for each key/value pair. Parameters: `function(key, value, path, state)`. See below for details.

**path**
> *Optional. Base path to prepend to callback parameter.

**state**
> *Optional.* State object passed down the hierarchy. See below for details.

### Returns

Nothing.

***
