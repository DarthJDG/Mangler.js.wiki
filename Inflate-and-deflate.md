## Deflate

Takes a JavaScript object and squashes its nested objects and arrays into a single level:

``` js
Mangler.deflate(object[, options])
```
 - `object` is the `<object>` of which properties to deflate
 - `options` is an `<object>` with optional parameters

Example object:

``` js
o = {
	user: {
		id: 'jsmith',
		name: 'John Smith',
		roles: ['Admin', 'User']
	}
};
```

When called without options, will completely flatten the object resulting in:

``` js
Mangler.deflate(o);

Result:

{
	user_id: "jsmith",
	user_name: "John Smith",
	user_roles_0: "Admin",
	user_roles_1: "User"
}
```

Optionally, it can be limited to only take a certain number of iterations from the root:

``` js
Mangler.deflate(o, { limit: 1 });

{
	user_id: "jsmith",
	user_name: "John Smith",
	user_roles: ["Admin", "User"],
}
```

By default it generates snake_case property names for deflated items, specify the `transform` option to use one of the above text transformations.

``` js
Mangler.deflate(o, { transform: 'camel' });

Result:

{
	userId: "jsmith",
	userName: "John Smith",
	userRoles0: "Admin",
	userRoles1: "User"
}
```

Object properties will be deflated in-place, clone the object first if you need the original structure, or reverse it with...

## Inflate

Reverses the effect of deflate. When called on the first two results above without options, it restores the original object.

``` js
Mangler.inflate(o);
```

With the `limit` option, you can limit processing to a certain number of levels, starting from the last word of the property name:

``` js
Mangler.inflate(o, { limit: 1 });

Result:

{
	user: {
		id: "jsmith"
		name: "John Smith"
	},
	user_roles: ["Admin", "User"]
}
```

You can also use the `transform` option to run the resulting property names through `.transform()`, and the `from` option to change how words are detected in property names. Both of these options default to snake_case.

## Conclusion

As usual, you can call all the above methods on `Mangler()` object collections as well to apply them to all items, just leave out the first parameter.

If you have any feature suggestions, please let me know in the comments below.