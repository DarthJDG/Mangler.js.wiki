Checks whether parameter is an object literal.

    Mangler.isObject(parameter)

**parameter**
> Any literal, variable or object property to check.

### Returns

Returns **true** if parameter is an object literal, **false** otherwise.

***

	Mangler.isObject({});             // Returns: true
	Mangler.isObject([]);             // Returns: false
	Mangler.isObject(new Date());     // Returns: false
	Mangler.isObject(function() {});  // Returns: false
