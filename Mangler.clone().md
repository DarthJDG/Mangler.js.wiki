Creates a deep copy of an object or array

    Mangler.clone(object)

**object**
> Object or array to copy.

### Returns

Returns a deep copy of `object`.

***

The `Mangler.clone()` function traverses all **arrays** and **objects** passed as the `object` parameter and creates copies of them. The returned object will be identical to the one that's passed, but no references will point to the original data.

    var data = { firstname: 'John', lastname: 'Smith' };
    var clone = Mangler.clone(data);
    
    clone.firstname = 'Fred';
    
    console.log(clone);
    console.log(data);

Outputs the following:

    { firstname: 'Fred', lastname: 'Smith' }
    { firstname: 'John', lastname: 'Smith' }
