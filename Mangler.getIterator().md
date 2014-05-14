Returns the iterator function for an object.

    Mangler.getIterator(object)

**object**
> An *object* to get the iterator function for. Alternatively you can pass a type name *string*, as returned by **[[Mangler.getType()]]**.

### Returns

Returns an iterator function in the form of `function(object, callback)`, or `null` if object is non-iterable.

***

Gets an iterator function for any object that's supported by Mangler.js:

	var a = Mangler([1, 2, 3]);
	
	var each = Mangler.getIterator(a);
	if(each) each(a, function() { /* Do something */ });

The above example is identical to:

	var a = Mangler([1, 2, 3]);
	
	Mangler.each(a, function() { /* Do something */ });

To check whether an object type is iterable:

	var isIterable = !!Mangler.getIterator('Date');     // false

For supported object types and to add support for other objects, see **[[Mangler.registerType()]]**.
