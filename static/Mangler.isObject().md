Checks if parameter is an object literal.

``` js
Mangler.isObject(parameter)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
|**parameter**|Any||Any value, variable or object to check.

### Returns

Returns `true` if parameter is an object literal, `false` otherwise.

***

``` js
Mangler.isObject({});             // true
Mangler.isObject([]);             // false
Mangler.isObject(new Date());     // false
Mangler.isObject(function() {});  // false
```
