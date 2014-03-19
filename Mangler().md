A global object factory function that creates and returns a mangler object.

    Mangler([item])

**item**
> *Optional.* Any literal, object or array of items to add.

### Returns

Returns a reference to the newly created mangler object.

***

If called without parameters or an empty array, an empty mangler object will be created and returned. The `item` is added via the **[[.add()]]** method.

In the following example, `a` and `b` mangler objects are identical:

    var data = { id: '001', name: 'John Smith' };
    
    var a = Mangler(data);
    var b = Mangler().add(data);
    
    console.log(a.items);

Outputs the following:

    [{ id: '001', name: 'John Smith' }]

To access the items contained in a mangler object, read the **[[.items[ ]|.items]]** array. Note that even if only a single item is added, `.items` will still be an array of one.
