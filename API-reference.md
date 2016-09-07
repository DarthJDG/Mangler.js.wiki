## Globals

| Global | Description |
|--------|-------------|
|[[Mangler([items])|Mangler()]]|The main entry point of the library, creates a mangler object from the passed items and returns a reference to it.

## Mangler object properties

| Property | Description |
|----------|-------------|
|[[.items[ ]|.items]]|An array of items contained in the mangler object.

## Mangler object methods

| Method | Description |
|--------|-------------|
|[[.add(item[, item...])|.add()]]|Adds items or arrays of items to the mangler object.
|[[.aggregate(function[, options])|.aggregate()]]
|[[.clear()]]
|[[.clone()]]|Creates a deep copy of the mangler object and all its items.
|[[.copy()]]
|[[.deflate([options])|.deflate()]]|Flatten top-level objects by importing the properties of all nested objects.
|[[.each(callback)|.each()]]|Iterates through all items.
|[[.explore(callback[, state])|.explore()]]|Traverses all objects and arrays.
|[[.extract(filter[, options])|.extract()]]|Extract parts of your data with path filters.
|[[.filter(test)|.filter()]]
|[[.find(test)|.find()]]
|[[.findOne(test)|.findOne()]]
|[[.first([test])|.first()]]
|[[.get(index)|.get()]]|Returns the item with the given index.
|[[.index(generator[, delimiter])|.index()]]|Builds a lookup object from the items array, using an object property or a custom key generator.
|[[.inflate([options])|.inflate()]]
|[[.last([test])|.last()]]
|[[.limit(size)|.limit()]]
|[[.merge(source)|.merge()]]
|[[.push(item[, item...])|.push()]]|Adds items to the mangler object.
|[[.remove(item)|.remove()]]|Removes an item.
|[[.rename(dictionary)|.rename()]]
|[[.test(test)|.test()]]
|[[.transform(options)|.transform()]]

## Utility functions

| Function | Description |
|----------|-------------|
|[[Mangler.aggregate(object, function[, options])|Mangler.aggregate()]]
|[[Mangler.clone(object)|Mangler.clone()]]|Create a deep copy of an object or array.
|[[Mangler.compareType(a, b)|Mangler.compareType()]]
|[[Mangler.deflate(object[, options])|Mangler.deflate()]]
|[[Mangler.each(object, callback)|Mangler.each()]]|Iterate through items of an object or array, calling a function for each element.
|[[Mangler.explore(object, callback, state)|Mangler.explore()]]|Traverses all nested objects and arrays, calling a function for each key/value pair.
|[[Mangler.extract(object, filter[, options])|Mangler.extract()]]
|[[Mangler.filter(object, test)|Mangler.filter()]]
|[[Mangler.find(object, test)|Mangler.find()]]
|[[Mangler.findOne(object, test)|Mangler.findOne()]]
|[[Mangler.first(object[, test])|Mangler.first()]]
|[[Mangler.get(object, key)|Mangler.get()]]
|[[Mangler.getPath(object, path)|Mangler.getPath()]]
|[[Mangler.index(object, generator[, delimiter])|Mangler.index()]]
|[[Mangler.inflate(object[, options])|Mangler.inflate()]]
|[[Mangler.isArray(parameter)|Mangler.isArray()]]|Checks whether parameter is an array.
|[[Mangler.isEmpty(parameter)|Mangler.isEmpty()]]
|[[Mangler.isMangler(parameter)|Mangler.isMangler()]]
|[[Mangler.isObject(parameter)|Mangler.isObject()]]|Checks whether parameter is an object literal.
|[[Mangler.last(object[, test])|Mangler.last()]]
|[[Mangler.merge(destination, source)|Mangler.merge()]]|Copies properties from one object to another.
|[[Mangler.rename(object, dictionary)|Mangler.rename()]]
|[[Mangler.test(parameter, test)|Mangler.test()]]
|[[Mangler.tokenize(string)|Mangler.tokenize()]]|Break down an identifier name to an array of words.
|[[Mangler.transform(object[, options])|Mangler.transform()]]

## Type handling

| Function | Description |
|----------|-------------|
|[[Mangler.mergeType(type, options)|Mangler.mergeType()]]|Merge handler bindings to add/remove features.
|[[Mangler.registerType(type, options)|Mangler.registerType()]]|Register handler functions for typed object instances.
|[[Mangler.removeType(type)|Mangler.removeType()]]
|[[Mangler.getCloner(object)|Mangler.getCloner()]]|Returns the cloning function for an object.
|[[Mangler.getIterator(object)|Mangler.getIterator()]]|Returns the iterator function for an object.
|[[Mangler.getGetter(object)|Mangler.getGetter()]]|Returns the getter function for an object.

## Miscellaneous

**[[Path filter format]]**
