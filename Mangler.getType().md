Returns the type of an object as a string.

    Mangler.getType(object)

**object**
> Any object instance to query its type.

### Returns

Returns a string with the object's type.

***
This function supports native javascript objects as well as user-defined types. If the parameter is **null**, it returns `'null'` as a string. If the parameter is **undefined**, it returns `'undefined'`.

For user-defined object instances it returns the constructor's name.

	Mangler.getType([]);               // Returns: 'Array'
	Mangler.getType(Mangler());        // Returns: 'ManglerObject'
	Mangler.getType({});               // Returns: 'Object'
	Mangler.getType(function() {});    // Returns: 'Function'
	Mangler.getType(null);             // Returns: 'null'
