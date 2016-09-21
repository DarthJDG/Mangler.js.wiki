Checks if parameter is an array.

``` js
Mangler.isArray(parameter)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
|**parameter**|Any||Any value, variable or object to check.

### Returns

Returns `true` if parameter is a JavaScript array, `false` otherwise.

***

``` js
Mangler.isArray([]);               // true
Mangler.isArray(Mangler().items);  // true
Mangler.isArray({});               // false
Mangler.isArray(function() {});    // false
```
