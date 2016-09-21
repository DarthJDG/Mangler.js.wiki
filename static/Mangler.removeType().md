Unregisters a custom handler.

``` js
Mangler.removeType(type)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
|**type**|Instance<br>Function||An object instance or its constructor to remove all handlers for.

### Returns

`true` if a previous registration was found and removed.

***

Removes all handlers for an object type registered by **[[Mangler.registerType()]]** or **[[Mangler.mergeType()]]**. The following prevents all built-in processing of `Date` objects:

``` js
Mangler.removeType(Date);
```
