Checks whether parameter is a function.

    Mangler.isFunction(parameter)

**parameter**
> Any literal, variable or object property to check.

### Returns

Returns **true** if parameter is a function, **false** otherwise.

***

	Mangler.isFunction(function() {});  // Returns: true
	Mangler.isFunction(Mangler);        // Returns: true
	Mangler.isFunction({});             // Returns: false
	Mangler.isFunction([]);             // Returns: false
