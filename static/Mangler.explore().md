Traverses all nested objects and arrays, calling a function for each key/value pair.

``` js
Mangler.explore(object, callback[, state])
```

| Parameter | Description |
|-----------|-------------|
|**object**|Object or array to traverse.
|**callback**|Function to call for each key/value pair. Parameters: `function(key, value, state)`. See below for details.
|**state**|*Optional.* State object passed down the hierarchy. See below for details.

### Returns

Nothing.

***

This function is also used internally by some Mangler.js methods. It is identical to the **[[.explore()]]** mangler object method, but allows you to traverse any object or array passed as the first `object` parameter.

For a mangler object `m`, the following calls are identical:

``` js
m.explore(callback, state);
Mangler.explore(m.items, callback, state);
```

See **[[.explore()]]** for more information and usage.
