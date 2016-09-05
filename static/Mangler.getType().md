Returns the type of an object as a string.

    Mangler.getType(object)

**object**
> Any object to query its type.

### Returns

Returns a string with the object's type.

***
This function supports native javascript objects as well as user-defined types.

- If the parameter is **null**, it returns `'null'` as a string.
- If the parameter is **undefined**, it returns `'undefined'`.
- If the parameter is a **function**, it returns `'function'`.
- If the parameter is a **primitive value**, it returns `'$value'`.
- If the parameter is an **object instance**, it returns the constructor's name. If the object was created from an anonymous function, it returns `'$unknown'`.

	Mangler.getType([]);               // Returns: 'Array'
	Mangler.getType(Mangler());        // Returns: 'ManglerObject'
	Mangler.getType({});               // Returns: 'Object'
	Mangler.getType(function() {});    // Returns: 'function'
	Mangler.getType(null);             // Returns: 'null'
	Mangler.getType(5);                // Returns: '$value'
	
	var a = function() { };
	var b = new a();
	Mangler.getType(b);                // Returns: '$unknown'
	
	var c = function named() { };
	var d = new c();
	Mangler.getType(d);                // Returns: 'named'
