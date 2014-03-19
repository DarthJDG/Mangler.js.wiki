Switch an identifier name between snake_case, camelCase and TitleCase.

    Mangler.toCase(idname[, type])

**idname**
> String with the identifier name to convert, or an array of words.

**type**
> *Optional.* The type of case to convert `idname` to:
> - `'_'`: snake_case (default)
> - `'upper_'`: SNAKE_CASE uppercased
> - `'lower_'`: snake_case lowercased
> - `'camel'`: camelCase
> - `'title'`: TitleCase

### Returns

Returns the converted identifier name as a string.

***

If `idname` is a **string**, `Mangler.toCase()` will try to guess what case it is in, and splits it into an array of words. If an **array** is passed, it is used directly as a list of words.

The list of words are then put together in the required case set by the `type` parameter.

#### Word detection in idname string

If there are any underscores in `idname`, it will be treated as snake case. Otherwise, it will try to find word boundaries by looking at switches between numbers and uppercase and lowercase letters. This means that if you mix camel/title case with underscores, you camel/title case parts will be treated as a single word.

#### Conversion

Conversions between `_`, `upper_` and `lower_` should be safe, as well as converting from any snake case to `camel` or `title`. If `idname` is an array, it will be properly converted to any case.

Converting from `camel` and `title` might cause some problems when dealing with single letter words.
