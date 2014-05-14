**[[Mangler(item)|Mangler()]]**  
The main entry point of the library, creates a mangler object from the passed item and returns a reference to it.

## Mangler object properties

**[[.items[ ]|.items]]**  
An array of items contained in the mangler object.

## Mangler object methods

**[[.add(item)|.add()]]**  
Adds one or more items.

**[[.clone()]]**  
Creates a deep copy of the mangler object and all its items.

**[[.each(callback)|.each()]]**  
Iterates through all items.

**[[.explore(callback, path, state)|.explore()]]**  
Traverses all objects and arrays.

**[[.extract(filter, options)|.extract()]]**  
Extract parts of your data with path filters.

**[[.flatten(options)|.flatten()]]**  
Flatten top-level objects by importing the properties of all nested objects.

**[[.get(param)|.get()]]**  
Returns the item with the given index or test expression.

**[[.index(generator)|.index()]]**  
Builds a lookup object from the items array, using an object property or a custom key generator.

**[[.push(item)|.push()]]**  
Adds a single item as is.

**[[.remove(item)|.remove()]]**  
Removes an item.

## Utility functions

**[[Mangler.clone(object)|Mangler.clone()]]**  
Create a deep copy of an object or array.

**[[Mangler.each(object, callback)|Mangler.each()]]**  
Iterate through items of an object or array, calling a function for each element.

**[[Mangler.explore(object, callback, path, state)|Mangler.explore()]]**  
Traverses all nested objects and arrays, calling a function for each key/value pair.

**[[Mangler.getCloner(object)|Mangler.getCloner()]]**  
Returns the cloning function for an object.

**[[Mangler.getIterator(object)|Mangler.getIterator()]]**  
Returns the iterator function for an object.

**[[Mangler.getGetter(object)|Mangler.getGetter()]]**  
Returns the getter function for an object.

**[[Mangler.getType(object)|Mangler.getType()]]**  
Returns the type of an object as a string.

**[[Mangler.isArray(parameter)|Mangler.isArray()]]**  
Checks whether parameter is an array.

**[[Mangler.isObject(parameter)|Mangler.isObject()]]**  
Checks whether parameter is an object literal.

**[[Mangler.merge(destination, source)|Mangler.merge()]]**  
Copies properties from one object to another.

**[[Mangler.mergeType(type, options)|Mangler.mergeType()]]**  
Merge handler bindings to add/remove features.

**[[Mangler.registerType(type, options)|Mangler.registerType()]]**  
Register handler functions for typed object instances.

**[[Mangler.toCase(idname, type)|Mangler.toCase()]]**  
Switch an identifier name between snake_case, camelCase and TitleCase.

**[[Mangler.tokenize(string)|Mangler.tokenize()]]**  
Break down an identifier name to an array of words.

## Miscellaneous

**[[Path filter format]]**
