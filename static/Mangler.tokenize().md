Break down an identifier name to an array of words.

``` js
Mangler.tokenize(string)
```

| Parameter | Description |
|-----------|-------------|
|**string**|A **string** with the identifier name to break down. If an **array** is passed, it is returned as is.

### Returns

Returns a list of words in an array of strings.

***

This function is used internally by **[[Mangler.transform()]]**.

#### Word detection

If there are any underscores in `string`, it will be treated as snake case. Otherwise, it will try to find word boundaries by looking at switches between numbers and uppercase and lowercase letters. This means that if you mix camel/title case with underscores, your camel/title case parts will be treated as a single word.

#### Examples

``` js
Mangler.tokenize('some_id');                // = ['some', 'id']
Mangler.tokenize('camelCaseId2');           // = ['camel', 'Case', 'Id', '2']
Mangler.tokenize('DontMess_WithTheSnake');  // = ['DontMess', 'WithTheSnake']
```