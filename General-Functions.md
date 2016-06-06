# General functions

## <a name="vector-creation"></a>Vector Creation

jd.**vector**(*array*, [*dtype*], [*copyArray*])
* Creates a new vector using the given *array*
* *dtype* - a string representing the desired dtype.  If supplied,
all elements will be coerced to the given dtype.  If undefined
or null, the dtype will be inferred instead.  Inference will result in
whichever dtype matches all the elements if they are all consistent.
If any 2 elements have different dtypes, the inferred vector dtype will
be "object".  Any null or undefined elements are ignored when checking
for dtype consistency, but NaN elements are considered to have
"number" dtype.
* *copyArray* - a boolean with the default of true meaning the vector will
make and store a (shallow) copy of the given array.  If false, the array
will be used directly, so any dtype coercion will modify it in place.

jd.**seq**([*start*,] *stop*, [*step*], [*includeStop*])
* Generates a vector containing the sequence from *start* to *stop*.
For number vectors it's best to use integers rather than floats since
numerical imprecision may make *stop* unreliable when using floats.  
See `jd.seqOut` and `jd.linspace` for better float alternatives.
* To generate a sequence of characters, pass single-character strings
to *start* and *stop*.  The result will be a string vector with
characters sequenced according to character code (Unicode value) as
returned by
[String.prototype.charCodeAt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charCodeAt).
* *start* - number or character to start the sequence at (default 0)
* *stop* - number or character to stop the sequence at, exclusive by default
* *step* - a nonzero number representing the spacing between values, default 1.
Must be positive if start < stop and negative if start > stop.
* *includeStop* - a boolean controlling whether the stop value is inclusive
(default false)

jd.**seqOut**(*start*, *lengthOut*, *step*)
* Generates a vector containing *lengthOut* values, starting with *start* and
increasing by *step* for each successive value.  *step* may be negative
for successive decreases.
* *start* - can be a number to output a number sequence or a single-character
string to output a character sequence
* *lengthOut* - must be a nonnegative integer
* *step* - must be a number (default 1)

jd.**linspace**(*start*, *stop*, *length*)
* Generates a grid of numbers of a defined *length* going from *start* to
*stop*.  Both the *start* and *stop* values are inclusive.
* *start* and *stop* must be numbers, and *length* must be a nonnegative
integer

jd.**rep**(*values*, *times*)
* Creates a vector by repeating *values* the given number of *times*
* *values* - can be a vector, an array, or a single value.  If not a vector,
the dtype will be inferred (using the same logic as `jd.vector`).
* *times* - must be a nonnegative integer

jd.**repEach**(*values*, *times*)
* Creates a vector by repeating each element in *values* the given number
of *times*
* *values* - can be a vector, an array, or a single value.  If not a vector,
the dtype will be inferred (using the same logic as `jd.vector`).
* *times* - must be a nonnegative integer

jd.**repNa**(*times*, *dtype*)
* Creates a vector of the given *dtype* filled with missing values
repeated the given number of *times*
* *dtype* - must be a string representing the desired dtype
* *times* - must be a nonnegative integer

## <a name="dataframe-creation"></a>DataFrame Creation

jd.**df**(*columns*, [*colNames*])
* Creates a data frame with the given columns and column names
* *columns* - can be either an array of columns or an object mapping
column names to columns.  In either case, a column can be either a vector,
array, or scalar.  If a column is not a vector, the dtype will be inferred.
The lengths of all vectors and arrays must be the same when not equal to 1.
All scalars and length 1 vectors or arrays will have their value repeated
across all rows.
* *colNames* - is an optional string vector or array with the same length as
*columns*.  If *columns* is an object, *colNames* will determine the
order of the columns, but its elements must match all the keys in *columns*.
If *columns* is an object and *colNames* is undefined, the order is
determined by the order of `Object.keys(columns)`.

jd.**dfFromObjArray**(*objArray*, [*colOrder*])
* Creates a data frame from an array of objects representing rows.  The
dtypes of all of the resulting column vectors will be inferred.
* *objArray* - must be an array of objects
* *colOrder* - is an optional string vector or array defining the order
of columns in the data frame.  If defined, any property not in
*colOrder* is ignored.
If *colOrder* is undefined, all non-inhereted enumerable properties are
used, and the resulting column order should be considered arbitrary.

jd.**dfFromMatrix**(*matrix*, [*colNames*])
* Creates a data frame from a matrix (i.e. an array of row arrays).  The
dtypes of all of the resulting column vectors will be inferred.
* *matrix* - must be an array with every element a row array of the
the same length
* *colNames* - is an optional string vector or array the same length as
every row array in *matrix*

jd.**dfFromMatrixWithHeader**(*matrix*)
* Creates a data frame from a matrix just like `jd.dfFromMatrix`, except
the first row of *matrix* is treated as the header of column names

## <a name="conversion"></a>Conversion

jd.**unpack**(*obj*)
* Unpacks a "packed" jsdataframe vector or data frame to finish deserialization.
This function reverses the result of calling `vector.pack` or `df.pack`
and returns the vector or data frame, respectively.

## <a name="concatenation"></a>Concatenation

The concatenation methods below accept a variable number of arguments,
but to pass an array of arguments instead you can use
[Function.prototype.apply](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply) as follows:
<code>jd.vCat.apply(jd,&nbsp;array)</code>

Beware that different browsers have different limits regarding the maximum
length of the array (see http://stackoverflow.com/a/22747272 for example)

jd.**vCat**(...*args*)
* Concatenates an arbitrary number of vectors, arrays, and/or scalars into
a single vector
* The resulting dtype will be inferred based on the fully concatenated
elements using the same logic as `jd.vector`

jd.**colCat**(...*args*)
* Concatenates an arbitrary number of data frames, vectors, arrays, and/or
scalars by column into a single data frame.  Vectors and arrays are oriented
as columns in the result.  All data frames and vectors/arrays must
have the same row count and length, respectively, when not equal to 1.  In the
scalar or length 1 case, the value will be repeated across all rows.
* Column names for data frames will be preserved, but vectors, arrays, and
scalars will have null column name.  A shorthand way of assigning a
column name in the latter case is to wrap the vector, array, or scalar
as a value in an object, with the key being the column name (e.g.
`{colName: vector}`).

jd.**rowCat**(...*args*)
* Concatenates an arbitrary number of data frames, vectors, arrays, and/or
scalars by row into a single data frame.  Vectors and arrays are oriented as
rows in the result.  All data frames must have the same number of columns,
and all vectors/arrays must also have a consistent length.
In the scalar or length 1 case, the value will be repeated across all columns.
* Column names will be preserved if they are identical across all data frame
arguments.  For each column position, any inconsistency in column names will
cause the resulting column name at that position to be null.
* No attempt is made to align columns by column names (unlike in R)

jd.**strCat**(...*args*)
* Performs element-wise string concatenation on an arbitrary number of vectors,
arrays, and/or scalars.  Any missing values in any of the arguments will
yield nulls in the corresponding elements of the result.
All other non-string elements will be converted to strings before concatenation.
The lengths of all vector and array arguments must be the same when
not equal to 1.


## <a name="selection-support"></a>Selection Support

This section contains types that support flexible selection within vectors
and data frames.  Selectors are used in 3 different contexts:

1. Standard element/row indexing
  * applies to the selector in `vector.s` and `vector.sMod` and the row selector
  in `df.s` and `df.sMod`
  * selection can use boolean indexing or integer indexing
2. Column indexing
  * applies to the column selector in `df.s`, `df.sMod`, `df.loc`,
  `df.locMod`, and other data frame methods where columns can be selected
  * selection can use boolean indexing, integer indexing, or column name
  lookup
3. Key lookup indexing (not implemented yet)
  * applies to `vector.locIdx`, `df.loc`, `df.locMod`, and `df.locIdx`
  * selection is always based on lookup using the supplied lookup keys

In all contexts, valid selectors can be combined by wrapping them in
arrays (potentially nested) to specify more complicated selections.
For example, if `vector` is a vector, `vector.s(0)` selects the first
element, and `vector.s(jd.rng(-2))` selects the last 2 elements, so
we can retrieve the first element along with the last 2 in a single
selection as follows:

`vector.s([0, jd.rng(-2)])`

### <a name="range"></a>Range

Ranges can be used to represent a range of values.  They're used to support
convenient integer indexing, column name indexing, or key lookup indexing
of values.  A range consists of a *start* value and a *stop* value.
The *start* is always inclusive, but the interpretation of the *stop*
depends on the context the range is being use for.  When used for integer
indexing, *stop* is exclusive by default.  This is consistent with the
arguments for
[Array.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice).  When used for column name indexing or
key lookup indexing, *stop* is inclusive by default.  In all cases,
the default behavior can be overridden during construction of the range.

The interpretation of a range in the cases of column name indexing and
key lookup is to select all elements beginning with the first element
matching *start* and continuing through to the last element matching
*stop* if inclusive, or stopping right before the first element
matching *stop* if exclusive.  Unless *start* or *stop* are undefined,
both need to match some element in the first place, or else an error will
be thrown.

jd.**rng**(*start*, [*stop*], [*includeStop*])
* Creates a range of values to index by.  *start* is always inclusive,
but if *includeStop* is unspecified, *stop* is exclusive for integer
indexing and inclusive in all other cases.  This behavior can be
overridden by directly setting *includeStop* to true or false.  If using
a string for *start* and a number for *stop* (or vice versa) for column name
lookup, the specification of *includeStop* is required to avoid ambiguity.
* Either *start* or *stop* can be set to undefined, in which case there's no
lower/upper bound to the range, respectively.  If *stop* is undefined,
the value of *includeStop* makes no difference.

range.**ex**()
* Turns the range into an exclusion so that only elements *not* in the
range will be selected

### <a name="by-dtype"></a>By Dtype

A ByDtype object is used for convenient column indexing on a data frame based
on the column dtypes.

jd.**byDtype**(*dtypes*)
* Creates a ByDtype object to select columns matching the given *dtypes*
* *dtypes* - can be a string vector, array, or scalar.  All string
elements must be valid dtypes or an error will be thrown.  Duplicate
entries have no effect.

byDtype.**ex**()
* Turn the ByDtype object into an exclusion so that only columns
*not* having the given dtypes will be selected

### <a name="exclusion"></a>Exclusion

An Exclusion object wraps a selector so that the result of integer indexing,
column name indexing, or key lookup is the opposite of what's
selected by the selector.  In other words, the resulting selection will
be all elements that the selector did *not* select.

jd.**ex**(*selector*)
* Creates an exclusion based on the *selector*.  Most specialized selectors
already have an `ex()` method that serves the same purpose, but this
function can wrap a *selector* that's a scalar or array as well.

## <a name="printing"></a>Printing

jd.**printingOpts**
* An object storing configuration options for printing vectors and data frames

jd.printingOpts.**getMaxWidth**()
* Returns the max number of characters to print per line
* Factory default is 79

jd.printingOpts.**setMaxWidth**(*maxWidth*)
* Sets the max number of characters to print per line

jd.printingOpts.**getMaxLines**() -
* Returns the default max lines to print (approximately)
* Factory default is 10

jd.printingOpts.**setMaxLines**(*maxLines*) -
* Sets the default max lines to print (approximately)

jd.printingOpts.**setPrintFunction**(*callback*) -
* Set the function to be called whenever a vector or data frame is printed.
The default is to output to console using `console.log`.
* signature: **callback**(*stringToPrint*)
  * *stringToPrint* - the string to have printed

vector.**p**([*maxLines*]) -
* Prints the contents of this vector
* *maxLines* - is a positive integer representing the approximate maximum
number of lines to print

vector.**printToString**([*maxLines*]) -
* Returns a string containing what would be printed by `vector.p`

df.**p**([*maxLines*]) -
* Prints the contents of this data frame
* *maxLines* - is a positive integer representing the approximate
maximum number of rows to print of the data frame

df.**printToString**([*maxLines*]) -
* Returns a string containing what would be printed by `df.p`
