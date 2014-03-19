Iterate through items of an object or array, calling a function for each element.

    Mangler.each(object, callback)

**object**
> Object or array to iterate.

**callback**
> Function to call for each item. Parameters: `function(key, value)`

### Returns

Nothing.

***

If you pass an **array** as the `object` parameter, the `callback` function will be called once for each element, with the array index as `key`, and the element as the `value`.

If you pass an **object**, `callback` will be called once for each object property, with the property name as `key`, and the property value as `value`.
