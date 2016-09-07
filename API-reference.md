## Globals

| Global | Description |
|--------|-------------|
|[[Mangler()]]|The main entry point of the library, creates a mangler object from the passed items and returns a reference to it.

## Mangler object properties

| Property | Description |
|----------|-------------|
|[[.items[ ]|.items]]|An array of items contained in the mangler object.

## Mangler object methods

| Method | Description |
|--------|-------------|
|[[.add()]]|Adds items or arrays of items to the mangler object.
|[[.aggregate()]]
|[[.clear()]]
|[[.clone()]]|Creates a deep copy of the mangler object and all its items.
|[[.copy()]]
|[[.deflate()]]|Flatten top-level objects by importing the properties of all nested objects.
|[[.each()]]|Iterates through all items.
|[[.explore()]]|Traverses all objects and arrays.
|[[.extract()]]|Extract parts of your data with path filters.
|[[.filter()]]
|[[.find()]]
|[[.findOne()]]
|[[.first()]]
|[[.get()]]|Returns the item with the given index.
|[[.index()]]|Builds a lookup object from the items array, using an object property or a custom key generator.
|[[.inflate()]]
|[[.last()]]
|[[.limit()]]
|[[.merge()]]
|[[.push()]]|Adds items to the mangler object.
|[[.remove()]]|Removes an item.
|[[.rename()]]
|[[.test()]]
|[[.transform()]]

## Utility functions

| Function | Description |
|----------|-------------|
|[[Mangler.aggregate()]]
|[[Mangler.clone()]]|Create a deep copy of an object or array.
|[[Mangler.compareType()]]
|[[Mangler.deflate()]]
|[[Mangler.each()]]|Iterate through items of an object or array, calling a function for each element.
|[[Mangler.explore()]]|Traverses all nested objects and arrays, calling a function for each key/value pair.
|[[Mangler.extract()]]
|[[Mangler.filter()]]
|[[Mangler.find()]]
|[[Mangler.findOne()]]
|[[Mangler.first()]]
|[[Mangler.get()]]
|[[Mangler.getPath()]]
|[[Mangler.index()]]
|[[Mangler.inflate()]]
|[[Mangler.isArray()]]|Checks whether parameter is an array.
|[[Mangler.isEmpty()]]
|[[Mangler.isMangler()]]
|[[Mangler.isObject()]]|Checks whether parameter is an object literal.
|[[Mangler.last()]]
|[[Mangler.merge()]]|Copies properties from one object to another.
|[[Mangler.rename()]]
|[[Mangler.test()]]
|[[Mangler.tokenize()]]|Break down an identifier name to an array of words.
|[[Mangler.transform()]]

## Type handling

| Function | Description |
|----------|-------------|
|[[Mangler.mergeType()]]|Merge handler bindings to add/remove features.
|[[Mangler.registerType()]]|Register handler functions for typed object instances.
|[[Mangler.removeType()]]
|[[Mangler.getCloner()]]|Returns the cloning function for an object.
|[[Mangler.getIterator()]]|Returns the iterator function for an object.
|[[Mangler.getGetter()]]|Returns the getter function for an object.

## Miscellaneous

**[[Path filter format]]**
