Checks if parameter is a mangler object.

``` js
Mangler.isMangler(parameter)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
|**parameter**|Any||Any value, variable or object to check.

### Returns

Returns `true` if parameter is a mangler object, `false` otherwise.

***

``` js
Mangler.isMangler({});               // false
Mangler.isMangler([]);               // false
Mangler.isMangler(new Date());       // false
Mangler.isMangler(function() {});    // false
Mangler.isMangler(Mangler());        // true
Mangler.isMangler(Mangler([1, 2]);   // true
```
