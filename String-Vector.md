# String Vector

strVec.**nChar**()
* Returns a number vector containing the number of characters in each
string element

strVec.**charAt**(*index*)
* Returns the result of element-wise application of [String.prototype.charAt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charAt)
* *index* - can be a single integer or an integer vector/array of the
same length as this vector

strVec.**trim**()
* Returns the result of element-wise application of [String.prototype.trim](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim)

strVec.**strSlice**(*beginSlice*, [*endSlice*])
* Returns the result of element-wise application of [String.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice)
* *beginSlice* and *endSlice* can be single integers or integer vectors/arrays
of the same length as this vector.  *endSlice* is optional.

strVec.**substr**(*start*, [*length*])
* Returns the result of element-wise application of [String.prototype.substr](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substr)
* *start* and *length* can be single integers or integer vectors/arrays
of the same length as this vector.  *length* is optional.

strVec.**strIncludes**(*searchString*, [*position*])
* Returns the result of element-wise application of [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)
* *searchString* and *position* can be scalars or vectors/arrays
of the same length as this vector.  *position* is optional.

strVec.**startsWith**(*searchString*, [*position*])
* Returns the result of element-wise application of [String.prototype.startsWith](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
* *searchString* and *position* can be scalars or vectors/arrays
of the same length as this vector.  *position* is optional.

strVec.**endsWith**(*searchString*, [*position*])
* Returns the result of element-wise application of [String.prototype.endsWith](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
* *searchString* and *position* can be scalars or vectors/arrays
of the same length as this vector.  *position* is optional.

strVec.**strIndexOf**(*searchValue*, [*fromIndex*])
* Returns the result of element-wise application of [String.prototype.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf)
* *searchValue* and *fromIndex* can be scalars or vectors/arrays
of the same length as this vector.  *fromIndex* is optional.

strVec.**strLastIndexOf**(*searchValue*, [*fromIndex*])
* Returns the result of element-wise application of [String.prototype.lastIndexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/lastIndexOf)
* *searchValue* and *fromIndex* can be scalars or vectors/arrays
of the same length as this vector.  *fromIndex* is optional.

strVec.**regexMatch**(*regexp*)
* Returns the result of element-wise application of [String.prototype.match](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match)
* Only the first element of each match result is returned.  Failed matches
result in nulls.

strVec.**regexSearch**(*regexp*)
* Returns the result of element-wise application of [String.prototype.search](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search)

strVec.**regexTest**(*regexp*)
* Returns the result of element-wise application of [RegExp.prototype.test](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test)

strVec.**strReplace**(*regexp*, *newSubStr*)
* Returns the result of element-wise application of [String.prototype.replace](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace)

strVec.**toLowerCase**()
* Returns the result of element-wise application of [String.prototype.toLowerCase](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase)

strVec.**toUpperCase**()
* Returns the result of element-wise application of [String.prototype.toUpperCase](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase)

## Categorization

strVec.**setOrder**()

strVec.**order**

strVec.**toCodes**()

