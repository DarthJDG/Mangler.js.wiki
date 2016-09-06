**[[Mangler([items])|Mangler()]]**<br>
The main entry point of the library, creates a mangler object from the passed items and returns a reference to it.

## Mangler object properties

**[[.items[ ]|.items]]**<br>
An array of items contained in the mangler object.

## Mangler object methods

**[[.add(item[, item...])|.add()]]**<br>
Adds items or arrays of items to the mangler object.

**[[.aggregate(function[, options])|.aggregate()]]**<br>

**[[.clear()]]**<br>

**[[.clone()]]**<br>
Creates a deep copy of the mangler object and all its items.

**[[.copy()]]**<br>

**[[.deflate([options])|.deflate()]]**<br>
Flatten top-level objects by importing the properties of all nested objects.

**[[.each(callback)|.each()]]**<br>
Iterates through all items.

**[[.explore(callback[, state])|.explore()]]**<br>
Traverses all objects and arrays.

**[[.extract(filter[, options])|.extract()]]**<br>
Extract parts of your data with path filters.

**[[.filter(test)|.filter()]]**<br>

**[[.find(test)|.find()]]**<br>

**[[.findOne(test)|.findOne()]]**<br>

**[[.first([test])|.first()]]**<br>

**[[.get(index)|.get()]]**<br>
Returns the item with the given index.

**[[.index(generator[, delimiter])|.index()]]**<br>
Builds a lookup object from the items array, using an object property or a custom key generator.

**[[.inflate([options])|.inflate()]]**<br>

**[[.last([test])|.last()]]**<br>

**[[.limit(size)|.limit()]]**<br>

**[[.merge(source)|.merge()]]**<br>

**[[.push(item[, item...])|.push()]]**<br>
Adds items to the mangler object.

**[[.remove(item)|.remove()]]**<br>
Removes an item.

**[[.rename(dictionary)|.rename()]]**<br>

**[[.test(test)|.test()]]**<br>

**[[.transform(options)|.transform()]]**<br>

## Utility functions

**[[Mangler.aggregate(object, function[, options])|Mangler.aggregate()]]**<br>

**[[Mangler.clone(object)|Mangler.clone()]]**<br>
Create a deep copy of an object or array.

**[[Mangler.compareType(a, b)|Mangler.compareType()]]**<br>

**[[Mangler.deflate(object[, options])|Mangler.deflate()]]**<br>

**[[Mangler.each(object, callback)|Mangler.each()]]**<br>
Iterate through items of an object or array, calling a function for each element.

**[[Mangler.explore(object, callback, state)|Mangler.explore()]]**<br>
Traverses all nested objects and arrays, calling a function for each key/value pair.

**[[Mangler.extract(object, filter[, options])|Mangler.extract()]]**<br>

**[[Mangler.filter(object, test)|Mangler.filter()]]**<br>

**[[Mangler.find(object, test)|Mangler.find()]]**<br>

**[[Mangler.findOne(object, test)|Mangler.findOne()]]**<br>

**[[Mangler.first(object[, test])|Mangler.first()]]**<br>

**[[Mangler.get(object, key)|Mangler.get()]]**<br>

**[[Mangler.getPath(object, path)|Mangler.getPath()]]**<br>

**[[Mangler.index(object, generator[, delimiter])|Mangler.index()]]**<br>

**[[Mangler.inflate(object[, options])|Mangler.inflate()]]**<br>

**[[Mangler.isArray(parameter)|Mangler.isArray()]]**<br>
Checks whether parameter is an array.

**[[Mangler.isEmpty(parameter)|Mangler.isEmpty()]]**<br>

**[[Mangler.isMangler(parameter)|Mangler.isMangler()]]**<br>

**[[Mangler.isObject(parameter)|Mangler.isObject()]]**<br>
Checks whether parameter is an object literal.

**[[Mangler.last(object[, test])|Mangler.last()]]**<br>

**[[Mangler.merge(destination, source)|Mangler.merge()]]**<br>
Copies properties from one object to another.

**[[Mangler.rename(object, dictionary)|Mangler.rename()]]**<br>

**[[Mangler.test(parameter, test)|Mangler.test()]]**<br>

**[[Mangler.tokenize(string)|Mangler.tokenize()]]**<br>
Break down an identifier name to an array of words.

**[[Mangler.transform(object[, options])|Mangler.transform()]]**<br>

## Type handling

**[[Mangler.mergeType(type, options)|Mangler.mergeType()]]**<br>
Merge handler bindings to add/remove features.

**[[Mangler.registerType(type, options)|Mangler.registerType()]]**<br>
Register handler functions for typed object instances.

**[[Mangler.removeType(type)|Mangler.removeType()]]**<br>

**[[Mangler.getCloner(object)|Mangler.getCloner()]]**<br>
Returns the cloning function for an object.

**[[Mangler.getIterator(object)|Mangler.getIterator()]]**<br>
Returns the iterator function for an object.

**[[Mangler.getGetter(object)|Mangler.getGetter()]]**<br>
Returns the getter function for an object.

## Miscellaneous

**[[Path filter format]]**
