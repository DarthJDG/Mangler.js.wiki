Traverses all nested objects and arrays, calling a function for each key/value pair.

    Mangler.explore(object, callback, [path, [state]])

**object**
> Object or array to traverse.

**callback**
> Function to call for each key/value pair. Parameters: `function(key, value, path, state)`. See below for details.

**path**
> *Optional.* Base path to prepend to callback parameter.

**state**
> *Optional.* State object passed down the hierarchy. See below for details.

### Returns

Nothing.

***

This function is also used internally by many Mangler.js methods. It is identical to the **[[.explore()]]** mangler object method, but allows you to traverse any object or array passed as the first `object` parameter.

If we create a mangler object:

	var m = Mangler(items);

then the following calls are identical:

	m.explore(callback, path, state);
	Mangler.explore(m.items, callback, path, state);

Please see **[[.explore()]]** for more info and usage.
