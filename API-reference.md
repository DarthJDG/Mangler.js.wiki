**[[Mangler(item)|Mangler()]]**  
The main entry point of the library, creates a mangler object from the passed item and returns a reference to it.

## Mangler object properties

**[[.items[ ]|.items]]**  
An array of items contained in the mangler object.

## Mangler object methods

**[[.add(item)|.add()]]**  
Adds one or more items.

**[[.clone()]]**  
Created a deep copy of the mangler object and all its items.

**[[.each(callback)|.each()]]**  
Iterates through all items.

**[[.explore(callback, path, state)|.explore()]]**  
Traverses all objects and arrays.

**[[.extract(filter, options)|.extract()]]**  
Extract parts of your data with path filters.

**[[.flatten(options)|.flatten()]]**  
Flatten top-level objects by importing the properties of all nested objects.

**[[.index(prop)|.index()]]**  
Returns items in an object keyed on the specified property for easy lookups.

**[[.push(item)|.push()]]**  
Adds a single item as is.

**[[.remove(item)|.remove()]]**  
Removes an item.

## Utility functions