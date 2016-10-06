Reads an object's item by index or key.

``` js
Mangler.get(object, key)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
|**object**|Instance||An object to get a value from.
|**key**|String<br>Number||The key or index of the value to get.

### Returns

Returns the item from the `object` with the corresponding `key`.

***

By default Mangler.js only supports objects, arrays and mangler objects. To add support for other object types, see **[[Mangler.registerType()]]**.

#### Example

``` js
a = [4, 5, 6];
o = {
	key: 'value'
};

Mangler.get(a, 1);       // Returns 5
Mangler.get(o, 'key');   // Returns 'value'
```
