This section covers basics about the terminology used throughout this documentation and the coding style used in the examples.

## Function and method syntax

When specifying function and method syntax, optional parameters are surrounded by square brackets:

``` js
Mangler.explore(iterable, callback[, path[, state]])
```

## Variable types

Variable types for options and parameters are enclosed in angle brackets. The following types are used throughout this documentation:

**Standard types:**
 - `<integer>` is a positive or negative integer
 - `<string>` is a standard JavaScript string
 - `<object>` is a standard object literal, instance of `Object`
 - `<array>` is a standard array, instance of `Array`
 - `<instance>` is an object instance, can be `<object>`, `<array>` or any object created by the `new` keyword
 - `<function>` is a JavaScript function
 - `<value>` is any primitive JavaScript value, i.e. numbers, strings, boolean values
 - `<any>` is literally anything

**Mangler.js specific:**
 - `<mangler>` is a mangler object, returned by `Mangler()` or its chainable methods
 - `<iterable>` is an object instance which can be iterated using `Mangler.each()`, i.e. `<object>`, `<array>` and `<mangler>` by default
 - `<test>` is a test expression that can be evaluated by `Mangler.test()`

## Coding style

In many of the examples, the `var` keyword is omitted to shorten code and reduce clutter. You should always declare your variables properly in production code.
