The main entry point of the library, creates a mangler object from the passed item and returns a reference to it.

``` js
Mangler([item])
```

| Parameter | Description |
|-----------|-------------|
|**item**|*Optional.* Any value, object or array of items to add.

### Returns

Returns a newly created mangler object instance.

***

The `item` parameter is added via the **[[.add()]]** method. If called without parameters or an empty array, an empty mangler object will be created and returned. `Mangler(item)` is identical to `Mangler().add(item)`.

To access the items contained in a mangler object directly, read the **[[.items[ ]|.items]]** array.