Merge handler bindings to add/remove features.

``` js
Mangler.mergeType(type, options)
```

| Parameter | Description |
|-----------|-------------|
|**type**|An *object* instance or its constructor to add/remove handlers for.
|**options**|An object of handler functions to register.

### Returns

Nothing.

### Options

> Same as the `options` parameter of **[[Mangler.registerType()]]**.

***

It is used to add/remove features of an existing type registration. All parameters are optional and will be directly merged with already registered options. To remove a certain feature, set the option's value to `null`.

Adding a simple iterator to `String` objects (registered by the **[[Mangler-natives]]** module):

``` js
Mangler.mergeType(String, { each: function(obj, callback) {
	for(var i = 0; i < obj.length; i++) {
		if(callback(i, obj.charAt(i)) === false) return;
	}
});
```

Prevent cloning of `Date` object (built-in feature):

``` js
Mangler.mergeType(Date, { clone: null });
```
