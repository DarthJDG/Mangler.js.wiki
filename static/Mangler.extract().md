Extract parts of your data with path filters.

``` js
Mangler.extract(data, filter[, options])
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
|**data**|Iterable||The data to extract values from.
|**filter**|String<br>Array.String<br>RegEx||Filter(s) for matching paths. See **[[Path filter format]]** for more details.
|**options**|Object||An object with optional method modifiers.

### Returns

Returns an array of matching values, or an empty array if no matches were found.

### Options

| Property | Type | Default | Description |
|----------|------|---------|-------------|
|**drilldown**|Boolean|`false`|Set to `true` to carry on matching sub-items of already matched objects. By default it doesn't process sub-items of matched objects.
|**key**|Boolean<br>String|`false`|Set to `true` to automatically add a `key` property to matched objects recording their key within their parent. You can also pass a string to specify a custom propery name instead of `key`.<br><br>If the parent is an **object**, it will be the property name of the item. If the parent is an **array**, it will be the array index.
|**method**|String|`'add'`|Set to `push` to change the method to use when adding matched **arrays** to the result list. See **[[.add()]]** and **[[.push()]]**.
|**prop**|Boolean<br>String|`false`|Set to `true` to automatically add a `prop` property to matched objects recording their last known property name. You can also pass a string to specify a custom propery name instead of `prop`.<br><br>If the parent is an **object**, it will be the same as the `key` option. If the parent is an **array**, it will be the last known property name in the parent chain. The result is an empty string for top-level objects.
|**test**|Test||If set, items will be tested by **[[Mangler.test()]]** in addition to the path filter.

***

The `Mangler.extract()` method extracts parts of your data by their path. It recursively traverses all **iterable** objects in the `data` looking for items that matches the `filter`. List of results will be returned in an array.

Apart from object literals and arrays, other typed objects may be made iterable and could be traversed. See **[[Mangler.registerType()]]** for details.

#### Example

``` js
data = {
	mobile_os: [
		{ id: '001', name: 'Android' },
		{ id: '002', name: 'iOS' }
	],
	desktop_os: [
		{ id: '003', name: 'Windows' },
		{ id: '004', name: 'Linux', sub_os: [
			{ id: '005', name: 'CentOS' },
			{ id: '006', name: 'Ubuntu' }
		]}
	]
}

os = Mangler.extract(data, 'mobile_os');

/*
	os = [
		{ id: '001', name: 'Android' },
		{ id: '002', name: 'iOS' }
	]
*/
```

#### Advanced filters

Filters can be as vague or as specific as you want them to be and can match anything anywhere in the object, not just top-level properties:

``` js
// Extract all name properties from all levels
os = Mangler.extract(data, 'name');
// os = ['Android', 'iOS', 'Windows', 'Linux', 'CentOS', 'Ubuntu']

// Extract all mobile OS names
os = Mangler.extract(data, 'mobile_os[].name');
// os = ['Android', 'iOS']

// Extract all linux distro names
os = Mangler.extract(data, 'desktop_os[1].sub_os[].name');
// os = ['CentOS', 'Ubuntu']
```

Filters also support wildcard characters, use `*` to substitute **zero or more levels** of references:

``` js
// Extract all desktop OS names, including distros
os = Mangler.extract(data, 'desktop_os.*.name');
// os = ['Windows', 'Linux', 'CentOS', 'Ubuntu']
```

You can also use `?` anywhere to match **partial property names**. The filter `?_os` collects top-level objects from both the `mobile_os` and `desktop_os` arrays, yielding the following:

``` js
[
	{ id: '001', name: 'Android' },
	{ id: '002', name: 'iOS' },
	{ id: '003', name: 'Windows' },
	{ id: '004', name: 'Linux', sub_os: [
		{ id: '005', name: 'CentOS' },
		{ id: '006', name: 'Ubuntu' }
	]}
]
```

Use and array of strings or the `|` character to pass multiple filters. In this example the filter `'mobile_os|desktop_os'` or `['mobile_os', 'desktop_os']` would match the same items as above.

You can even use a custom **RegExp** for more complex filters. For a complete reference on the `filter` parameter's format and how it matches against the object path, see **[[Path filter format]]**.

#### Drilldown option

By default `Mangler.extract()` will not go deeper into objects that match the filter. In the example above, even though `?_os` would have matched it, `sub_os` items were not extracted, because `desktop_os` has already matched the filter further up the hierarchy. To override this behaviour, set the `drilldown` option to `true`:

``` js
os = Mangler.extract(data, '?_os', { drilldown: true });

/*
	os = [
		{ id: '001', name: 'Android' },
		{ id: '002', name: 'iOS' },
		{ id: '003', name: 'Windows' },
		{ id: '004', name: 'Linux', sub_os: [
			{ id: '005', name: 'CentOS' },
			{ id: '006', name: 'Ubuntu' }
		]},
		{ id: '005', name: 'CentOS' },
		{ id: '006', name: 'Ubuntu' }
	]
*/
```

Note that because references are not destroyed, objects might be referenced multiple times in the resulting array. They are not cloned, all references point to the same original objects.

#### Key and prop options

The `key` option adds a property to matched objects recording their key in their parent. If the parent is an **object**, it will be a string containing the propery name. If the parent is an **array**, it will be the array index of the object.

The `prop` option is similar, but it only passes property names. If the matched object is part of an **array**, it looks further up in the parent tree until it finds a property name. If no property name is found, an empty string is used.

``` js
data = {
	manager: { name: 'John' },
	employees: [
		{ name: 'Fred' },
		{ name: 'Bill' }
	]
};

res = Mangler.extract(data, 'manager|employees', { key: true, prop: true });

/*
	res = [
		{ name: 'John', key: 'manager', prop: 'manager' },
		{ name: 'Fred', key: 0, prop: 'employees' },
		{ name: 'Bill', key: 1, prop: 'employees' }
	]
*/
```

You can also set the `key` and `prop` options to strings to change the name of the added properties:

``` js
res = Mangler.extract(data, 'manager|employees', { key: 'id', prop: 'type' });

/*
	res = [
		{ name: 'John', id: 'manager', type: 'manager' },
		{ name: 'Fred', id: 0, type: 'employees' },
		{ name: 'Bill', id: 1, type: 'employees' }
	]
*/
```
