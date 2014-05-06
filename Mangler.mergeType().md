Merge handler bindings to add/remove features.

    Mangler.registerType(type, options)

**type**
> A string with the type of object to change. Constructor name, as returned by **[[Mangler.getType()]]**.

**options**
> An object of handler functions to register.

### Returns

Nothing.

### Options

> Same as the `options` parameter of **[[Mangler.registerType()]]**.

***

It is used to add/remove features of an existing type registration. All parameters are optional and will be directly merged with already registered options. To remove a certain feature, set the option's value to `null`.

Adding a simple iterator to `String` objects (registered by the **[[Mangler-natives]]** module):

	Mangler.mergeType('String', { each: function(obj, callback) {
		for(var i = 0; i < obj.length; i++) {
			callback(i, obj.charAt(i));
		}
	});

Prevent cloning of `Date` object (built-in feature):

	Mangler.mergeType('Date', { clone: null });
