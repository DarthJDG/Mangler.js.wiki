Copies properties from one object to another.

``` js
Mangler.merge(destination, source)
```

| Parameter | Description |
|-----------|-------------|
|**destination**|The object to merge properties of `source` into.
|**source**|The object from which to copy properties.

### Returns

Returns a reference to `destination`.

***

Copies all top-level properties of `source` object into `destination`. The `source` object will not be modified in any way. If a property with the same name already exists in `destination`, it will be overwritten.

Note that `Mangler.merge()` does not create a deep copy of the `source` object, e.g. if you copy a property `.prop` with an object reference, then both `source.prop` and `destination.prop` will reference the same object. To create a deep copy, see **[[Mangler.clone()]]**.

#### Example

``` js
a = { firstname: 'John', lastname: 'Bond' };
b = { firstname: 'James', role: 'Secret Agent' };

Mangler.merge(a, b);

/*
	a = { firstname: 'James', lastname: 'Bond', role: 'Secret Agent' }
	b = { firstname: 'James', role: 'Secret Agent' }
*/
```
