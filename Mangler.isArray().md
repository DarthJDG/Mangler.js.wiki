Checks whether parameter is an array.

    Mangler.isArray(parameter)

**parameter**
> Any value, variable or object to check.

### Returns

Returns **true** if parameter is an array, **false** otherwise.

***

	Mangler.isArray([]);               // Returns: true
	Mangler.isArray(Mangler().items);  // Returns: true
	Mangler.isArray({});               // Returns: false
	Mangler.isArray(function() {});    // Returns: false
