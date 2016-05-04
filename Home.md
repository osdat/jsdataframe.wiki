# **jsdataframe**

## Overview

**Jsdataframe** is a JavaScript data wrangling library inspired by
data frame functionality in R and Python Pandas.  Vector and data frame
constructs are implemented to provide vectorized operations, summarization
methods, subset selection/modification, sorting, grouped
split-apply-combine operations, database-style joins, and more.
It is hoped that users of R and Python Pandas will find the concepts
in jsdataframe quite familiar.

This library should be considered alpha at this point.  Initial emphasis
has been focused on correctness and convenience rather than performance.
Method marked "TODO" in the documentation are currently unimplemented ideas.

## Installation

#### In a browser
```html
<script src="jsdataframe-min.js"></script>
```
The entire library is scoped under the `jsdataframe` namespace, but it
is recommended to assign the library to a variable named `jd` by
convention for quicker access to top-level functions:
```javascript
var jd = jsdataframe;
```

#### In Node.js

Using npm to install:
```
npm install jsdataframe
```
Loading the module:
```javascript
var jd = require('jsdataframe');
```

Jsdataframe does not currently have any dependencies, but ECMAScript 5
is a requirement.  Also, although ECMAScript 6 is *not* a requirement,
the following functions are polyfilled if not found:
* Number.isNaN
* Number.isInteger
* Array.prototype.findIndex
* String.prototype.includes
* String.prototype.startsWith
* String.prototype.endsWith


## Basic usage examples

```javascript
// Vector construction from an array
var numVec1 = jd.vector([0, 1, 4, 9, 16, 25]);

// Use "p" for printing to console.log by default
numVec1.p();
/*
Vector[dtype:number, size:6]
0:   0
1:   1
2:   4
3:   9
4:  16
5:  25
*/

// Vectors can be converted back to arrays using "toArray"
numVec1.toArray();   // [0, 1, 4, 9, 16, 25]

// We can construct the same vector using sequence generation
// and squaring
var numVec2 = jd.seq(6).pow(2);

// Check equality
numVec1.equals(numVec2);   // true

// Use "s" for subset selection:
// Select the first, third, fifth, and first element again
numVec1.s([0, 2, 4, 0]).p();
/*
Vector[dtype:number, size:4]
0:   0
1:   4
2:  16
3:   0
*/

// Select every element except for the first and last using a range
numVec1.s(jd.rng(1, -1)).p();
/*
Vector[dtype:number, size:4]
0:   1
1:   4
2:   9
3:  16
*/

// Swap first and last elements
numVec1.s([-1, jd.rng(1, -1), 0]).p();
/*
Vector[dtype:number, size:6]
0:  25
1:   1
2:   4
3:   9
4:  16
5:   0
*/

// Select the last element
numVec1.s(-1).p();
/*
Vector[dtype:number, size:1]
0:  25
*/

// Use "at" to retrieve a single scalar element
// rather than a 1-element vector
numVec1.at(-1);    // 25

// Generate another vector via repetition
var numVec3 = jd.rep([1, 2, 3], 2);
numVec3.p();
/*
Vector[dtype:number, size:6]
0:  1
1:  2
2:  3
3:  1
4:  2
5:  3
*/

// We can perform vectorized math like addition
numVec1.add(numVec3).p();
/*
Vector[dtype:number, size:6]
0:   1
1:   3
2:   7
3:  10
4:  18
5:  28
*/

// Vectorized "greater than" via "gt" returns a boolean vector
numVec1.gt(numVec3).p();
/*
Vector[dtype:boolean, size:6]
0:  false
1:  false
2:   true
3:   true
4:   true
5:   true
*/

// Boolean vectors can also be used for subset selection
numVec1.s(numVec1.gt(numVec3)).p();
/*
Vector[dtype:number, size:4]
0:   4
1:   9
2:  16
3:  25
*/

// Boolean vectors also support boolean logic
numVec1.s(numVec1.gt(numVec3).not()).p();
/*
Vector[dtype:number, size:2]
0:  0
1:  1
*/

// Various summary functions are available
numVec3.size();     // 6
numVec3.sum();      // 12
numVec3.mean();     // 2
numVec3.min();      // 1
numVec3.max();      // 3
numVec3.stdev();    // 0.894427
numVec3.nUnique();  // 3

// String vectors can also be created
var strVec1 = jd.vector(['a', 'b', 'a', 'b', 'a', 'c']);
strVec1.p();
/*
Vector[dtype:string, size:6]
0:  a
1:  b
2:  a
3:  b
4:  a
5:  c
*/

var strVec2 = jd.seqOut('a', 6);
strVec2.p();
/*
Vector[dtype:string, size:6]
0:  a
1:  b
2:  c
3:  d
4:  e
5:  f
*/

jd.strCat('letter ', strVec2.toUpperCase()).p();
/*
Vector[dtype:string, size:6]
0:  letter A
1:  letter B
2:  letter C
3:  letter D
4:  letter E
5:  letter F
*/

// Membership can be tested
strVec1.contains('a');  // true
strVec1.contains('e');  // false
strVec2.isIn(strVec1).p();
/*
Vector[dtype:boolean, size:6]
0:   true
1:   true
2:   true
3:  false
4:  false
5:  false
*/

strVec2.isIn(strVec1).which().p();
/*
Vector[dtype:number, size:3]
0:  0
1:  1
2:  2
*/

strVec1.unique().p();
/*
Vector[dtype:string, size:3]
0:  a
1:  b
2:  c
*/

strVec1.valueCounts().p();
/*
DataFrame[nRow:3, nCol:2, allDtype:null]
    value  count
0:      a      3
1:      b      2
2:      c      1
*/

// We can create data frames manually from vectors
var df1 = jd.df([strVec1, numVec1, numVec3], ['A', 'B', 'C']);
df1.p();
/*
DataFrame[nRow:6, nCol:3, allDtype:null]
    A   B  C
0:  a   0  1
1:  b   1  2
2:  a   4  3
3:  b   9  1
4:  a  16  2
5:  c  25  3
*/

// We can also create data frames from matrices or arrays of objects
var df2 = jd.dfFromMatrixWithHeader([
  ['A',       'B'],
  ['a',   'alpha'],
  ['b',   'bravo'],
  ['c', 'charlie'],
  ['d',   'delta'],
]);
df2.p();
/*
DataFrame[nRow:4, nCol:2, allDtype:string]
    A        B
0:  a    alpha
1:  b    bravo
2:  c  charlie
3:  d    delta
*/
var df3 = jd.dfFromObjArray([
  {A: 'a', B: 'alpha'},
  {A: 'b', B: 'bravo'},
  {A: 'c', B: 'charlie'},
  {A: 'd', B: 'delta'},
]);
df2.equals(df3);    // true


// Retrieve column names
df1.names().p();
/*
Vector[dtype:string, size:3]
0:  A
1:  B
2:  C
*/

// Retrieve column dtypes
df1.dtypes().p();
/*
DataFrame[nRow:3, nCol:2, allDtype:string]
    colName   dtype
0:        A  string
1:        B  number
2:        C  number
*/

// Use "s" for subset selection of rows and columns.
// The first argument is for rows and the second is for columns:
// Select first 3 rows and columns 'C' and 'A'
df1.s(jd.rng(0, 3), ['C', 'A']).p();
/*
DataFrame[nRow:3, nCol:2, allDtype:null]
    C  A
0:  1  a
1:  2  b
2:  3  a
*/

// To use all columns, leave out the column selector
df1.s(jd.rng(0, 3)).p();
/*
DataFrame[nRow:3, nCol:3, allDtype:null]
    A  B  C
0:  a  0  1
1:  b  1  2
2:  a  4  3
*/

// To use all rows, set the row selector to null
df1.s(null, ['C', 'A']).p();
/*
DataFrame[nRow:6, nCol:2, allDtype:null]
    C  A
0:  1  a
1:  2  b
2:  3  a
3:  1  b
4:  2  a
5:  3  c
*/

// Select all columns with "number" dtype
df1.s(null, jd.byDtype('number')).p();
/*
DataFrame[nRow:6, nCol:2, allDtype:number]
     B  C
0:   0  1
1:   1  2
2:   4  3
3:   9  1
4:  16  2
5:  25  3
*/

// Use "c" to retrieve individual column vectors
df1.c('A').p();
/*
Vector[dtype:string, size:6]
0:  a
1:  b
2:  a
3:  b
4:  a
5:  c
*/

// Use "cMod" to replace individual columns
df1.cMod('A', strVec2).p();
/*
DataFrame[nRow:6, nCol:3, allDtype:null]
    A   B  C
0:  a   0  1
1:  b   1  2
2:  c   4  3
3:  d   9  1
4:  e  16  2
5:  f  25  3
*/

// Use "insertCol" to add new columns
df1.insertCol('Answer', 42).p();
/*
DataFrame[nRow:6, nCol:4, allDtype:null]
    A   B  C  Answer
0:  a   0  1      42
1:  b   1  2      42
2:  a   4  3      42
3:  b   9  1      42
4:  a  16  2      42
5:  c  25  3      42
*/

// Note that df1 has not been modified.  All methods returned new copies.
df1.p();
/*
DataFrame[nRow:6, nCol:3, allDtype:null]
    A   B  C
0:  a   0  1
1:  b   1  2
2:  a   4  3
3:  b   9  1
4:  a  16  2
5:  c  25  3
*/

// Use "sort" to sort by one or more columns
df1.sort('A').p();
/*
DataFrame[nRow:6, nCol:3, allDtype:null]
    A   B  C
0:  a   0  1
1:  a   4  3
2:  a  16  2
3:  b   1  2
4:  b   9  1
5:  c  25  3
*/

// Use "updateCols" to select a subset of columns to update
df1.updateCols(jd.byDtype('number'), function(colVector) {
  return colVector.mul(-1);
}).p();
/*
DataFrame[nRow:6, nCol:3, allDtype:null]
    A    B   C
0:  a    0  -1
1:  b   -1  -2
2:  a   -4  -3
3:  b   -9  -1
4:  a  -16  -2
5:  c  -25  -3
*/

// Use "mapCols" to change or aggregate columns
df1.mapCols(jd.byDtype('number'), function(colVector) {
  return colVector.sum();
}).p();
/*
DataFrame[nRow:1, nCol:2, allDtype:number]
     B   C
0:  55  12
*/

// Use "groupApply" to perform grouped operations
df1.groupApply('A', function(dfSubset) {
  return dfSubset.mapCols(function(colVector) { return colVector.sum(); });
}).p();
/*
DataFrame[nRow:3, nCol:3, allDtype:null]
    A   B  C
0:  a  20  6
1:  b  10  3
2:  c  25  3
*/

// Use "join" for database-style joins
df1.join(df2, 'inner', {by: 'A'}).p();
/*
DataFrame[nRow:6, nCol:4, allDtype:null]
    A  B_x  C      B_y
0:  a    0  1    alpha
1:  b    1  2    bravo
2:  a    4  3    alpha
3:  b    9  1    bravo
4:  a   16  2    alpha
5:  c   25  3  charlie
*/

// You can use "toObjArray" or "toMatrix" to "export" data frame contents
df1.toObjArray()[0];    // { A: "a", B: 0, C: 1 }
```

This just scratches the surface.  The function catalog below should
provide a feel for the range of capabilities, and the different sections
of the API reference provide more detail about each function's behavior.

## General remarks

The primary data structures in jsdataframe are vectors and data frames.
Both follow immutable semantics, so even methods that sound like they
mutate (e.g. `df.insertCol` or `df.setNames`) just return new copies
containing the modifications.

#### Vectors

A vector can be thought of as a light wrapper over a JavaScript array
that provides "vectorized" operations which automatically apply to
each contained element without manual looping.
Every vector has a dtype that determines which methods it responds to.
You can convert to a different dtype using `vector.toDtype`.  The following
dtypes are supported:
* number
* boolean
* string
* date
* object

The "object" dtype is a catch-all for elements of any type.
All dtypes except for "object" have well-defined notions of equality and
ordering.  Since "object" does not have such notions, operations involving
sorting, membership, or key lookup (e.g. for joins or grouping) do not work
for vectors with "object" dtype.

Many functions have flexible arguments that can be either vectors, arrays,
or scalars.  When an array or scalar value is used instead of
a vector, most functions will convert the value into a vector using the
logic from `jd.vector` to infer the dtype.  You can always create a
vector manually with the desired dtype if the inferred result is
unsatisfactory.

All undefined, null, and NaN values are considered missing values for
dtype inference, but each dtype other than "object" will standardize
on using one of the above to consistently represent missing values
internally.  In particular, number vectors use NaN while all other
non-object dtypes use null.  Vector operations over missing values
will generally result in missing values.

For vectorized binary operations, lengths of both operands must match unless
one of the vectors/arrays is of length 1, in which case its value will be
broadcasted to match the length of the other vector.  This is the way
scalars are handled also.  For example, to multiply the sequence
of numbers `jd.seq(5)` by -1, you can simply use `jd.seq(5).mul(-1)`
rather than the more verbose `jd.seq(5).mul(jd.rep(-1, 5))`.

#### More comments on immutability

One consequence of immutability is that updates involving many elements
or rows should be performed in batch rather than one by one.  For example,
using methods like `vector.sMod` to update elements one by one is a recipe
for terrible performance.  Use "vectorized" methods like `vector.map`
instead.

Vectors provide access to their backing arrays through the "values"
property, but please do not modify such internal structures, as this
can lead to internal inconsistencies and erroneous results.  Instead,
use `vector.toArray` to get a copy of the array, or make a copy manually.
In general, the internal contents of all jsdataframe objects should be
considered read-only even though this isn't enforced by the
JavaScript itself.

#### Data frames

A data frame is effectively a list of vectors, where each vector
is a column and has a column name.  Each column can have a different dtype.
In this way, a data frame resembles a table in a relational database,
but stored in a column-oriented way.  Uniqueness of column names is not
enforced but is recommended in general.

Since data frames are column-oriented, subset selection and modification
involving columns is preferred over rows.  For example, `df.mapCols` and
`df.updateCols` are great general-purpose summarization/modification methods
that return their results as data frames, unlike their "mapRow" counterparts.


## API Overview

#### Vector Creation

jd.**vector**(*array*, [*dtype*], [*copyArray*]) -
  create a new vector using the given array

jd.**seq**([*start*,] *stop*, [*step*], [*includeStop*]) -
  generate a sequence with defined start and stop

jd.**seqOut**(*start*, *lengthOut*, *step*) -
  generate a sequence going a defined length out

jd.**linspace**(*start*, *stop*, *length*) -
  generate a grid of numbers of a defined length going from start to stop

jd.**rep**(*values*, *times*) -
  create a vector by repeating the given values a specified number of times

jd.**repEach**(*values*, *times*) -
  create a vector by repeating each value a specified number of times

jd.**repNa**(*times*, *dtype*) -
  create a vector of a given dtype filled with missing values

#### Data Frame Creation

jd.**df**(*columns*, [*colNames*]) -
  create a data frame with the given columns and column names

jd.**dfFromObjArray**(*objArray*, [*colOrder*]) -
  create a data frame from an array of objects representing rows

jd.**dfFromMatrix**(*matrix*, [*colNames*]) -
  create a data frame from a matrix (i.e. an array of row arrays)

jd.**dfFromMatrixWithHeader**(*matrix*) -
  variation of `jd.dfFromMatrix` that treats the first row of the matrix as a column header

#### Concatenation

jd.**vCat**(...*args*) -
  concatenate vectors, arrays, and/or scalars into a single vector

jd.**colCat**(...*args*) -
  concatenate data frames, vectors, arrays, and/or scalars by column into a single data frame

jd.**rowCat**(...*args*) -
  concatenate data frames, vectors, arrays, and/or scalars by row into a single data frame

jd.**strCat**(...*args*) -
  element-wise string concatenation of vectors, arrays, and/or scalars

#### Selection Support

jd.**rng**(*start*, [*stop*], [*includeStop*]) -
  create a range of values to index by

range.**ex**() -
  turn the range into an exclusion

jd.**byDtype**(*dtypes*) -
  create a ByDtype object to select columns matching the given *dtypes*

byDtype.**ex**() -
  turn the ByDtype object into an exclusion

vector.**ex**() -
  turn the vector into an exclusion

jd.**ex**(*selector*) -
  create an exclusion based on the *selector*

#### Conversion

jd.**deserialize**()  TODO

#### Printing

jd.**printingOpts** -
  object storing configuration options for printing vectors and data frames

jd.printingOpts.**getMaxWidth**() -
  return default max number of characters to print per line

jd.printingOpts.**setMaxWidth**(*maxWidth*) -
  set default max number of characters to print per line

jd.printingOpts.**getMaxLines**() -
  return default max lines to print (approximately)

jd.printingOpts.**setMaxLines**(*maxLines*) -
  set default max lines to print (approximately)

jd.printingOpts.**setPrintFunction**(*callback*) -
  set the function to be called whenever a vector or data frame is printed

vector.**p**([*maxLines*]) -
  print the contents of this vector

vector.**printToString**([*maxLines*]) -
  return a string containing what would be printed by vector.p

df.**p**([*maxLines*]) -
  print the contents of this data frame

df.**printToString**([*maxLines*]) -
  return a string containing what would be printed by df.p


## Base Vector

vector.**dtype** -
  the dtype of this vector (read only)

vector.**values** -
  the underlying array for this vector (read only)

vector.**size()** -
  return the number of elements in the vector

#### Conversion

vector.**toArray**() -
  return an Array copy of the vector's contents

vector.**toDtype**(*dtype*) -
  return a new vector with all values coerced to the given dtype

vector.**serialize**()  TODO

#### Missing Values

vector.**isNa**() -
  return a boolean vector that's true for every missing element

vector.**dropNa**() -
  return a new vector with all missing values removed

vector.**replaceNa**(*value*) -
  return a new vector with all missing values replaced by the given value

vector.**fillNa**()  TODO


#### Subset Selection / Modification

vector.**s**(*selector*) -
  return a vector subset

vector.**sMod**(*selector*, *values*) -
  return a modified vector with the selected subset replaced by *values*

vector.**at**(*i*) -
  return the element at integer index *i*

vector.**locIdx**(*lookupKeys*) - TODO
  return a vector of integer indices where the *lookupKeys* are located

vector.**head**([*n*]) -
  return a vector of the first *n* elements

vector.**tail**([*n*]) -
  return a vector of the last *n* elements

vector.**ifElse**(*cond*, *other*) -
  select elements from this vector or *other* based on the *cond* boolean vector

vector.**ex**() -
  turn a vector into an exclusion for opposite selection

#### Array.prototype Adaptations

vector.**map**(*callback*, [*thisArg*]) -
  return a vector with the results of applying the callback to each element

vector.**reduce**(*callback*, [*initialValue*]) -
  wrapper for Array.prototype.reduce

vector.**reduceRight**(*callback*, [*initialValue*]) -
  wrapper for Array.prototype.reduceRight

vector.**findIndex**(*callback*, [*thisArg*]) -
  wrapper for Array.prototype.findIndex

vector.**sort**([*compareFunction*]) -
  return a new vector with the result of sorting this vector

vector.**reverse**() -
  return a new vector with the result of reversing this vector

vector.**filter**(*callback*, [*thisArg*]) -
  return a vector of elements for which callback returns truthy

vector.**strJoin**([*separator*]) -
  join all elements into a string

vector.**combine**(...*vargs*, *func*) -
  return a vector resulting from applying func to zipped elements of multiple vectors


#### Comparison

vector.**eq**(*other*) -
  element-wise equality

vector.**neq**(*other*) -
  element-wise non-equality

vector.**lt**(*other*) -
  element-wise less than

vector.**gt**(*other*) -
  element-wise greater than

vector.**lte**(*other*) -
  element-wise less than or equal to

vector.**gte**(*other*) -
  element-wise greater than or equal to

vector.**between**(*lower*, *upper*, [*inclusive*]) TODO
  element-wise comparison for lower <= vector <= upper (inclusive by default)

vector.**equals**(*other*, [*tolerance*]) -
  return true (scalar) if all elements are equal up to numerical tolerance

#### Order-based

vector.**min**([*skipNa*]) -
  return the element with minimum value

vector.**max**([*skipNa*]) -
  return the element with maximum value

vector.**cuMin**([*skipNa*]) -
  return a vector containing cumulative minimum values

vector.**cuMax**([*skipNa*]) -
  return a vector containing cumulative maximum values

vector.**idxMin**([*skipNa*]) -
  return the integer index of the minimum element (first occurrence)

vector.**idxMax**([*skipNa*]) -
  return the integer index of the maximum element (first occurrence)

vector.**pMin**(*other*) -
  return a vector with element-wise minimums between this vector and other

vector.**pMax**(*other*) -
  return a vector with element-wise maximums between this vector and other

vector.**clip**(*lower*, *upper*) -
  element-wise clipping of values outside lower/upper range

vector.**rank**()   TODO

#### Membership

vector.**contains**(*value*) -
  return a boolean (scalar) indicating whether this vector contains *value*

vector.**isIn**(*values*) -
  return a boolean vector showing whether each element is contained in *values*

vector.**valueCounts**() -
  return a data frame containing each unique element along with its count

vector.**unique**() -
  return a new vector containing only the unique elements

vector.**nUnique**() -
  return the number of unique elements

vector.**duplicated**([*keep*]) -
  return a boolean vector indicating which elements are duplicates

vector.**intersect**(*other*) TODO

vector.**replace**()  TODO

vector.**describe**()  TODO

#### Index Caches

TODO


## Number Vector

#### Operators

numVec.**add**(*other*) -
  element-wise addition

numVec.**sub**(*other*) -
  element-wise subtraction

numVec.**mul**(*other*) -
  element-wise multiplication

numVec.**div**(*other*) -
  element-wise division

numVec.**mod**(*other*) -
  element-wise modulo (remainder)

numVec.**pow**(*other*) -
  element-wise power

#### Unary Functions

numVec.**abs**() -
  element-wise absolute value

numVec.**sqrt**() -
  element-wise square root

numVec.**sign**() -
  element-wise sign function

numVec.**ceil**() -
  element-wise integer ceiling

numVec.**floor**() -
  element-wise integer floor

numVec.**round**() -
  element-wise rounding to the nearest integer

numVec.**exp**() -
  element-wise exponentiation using base e (2.718...)

numVec.**log**() -
  element-wise natural logarithm

numVec.**sin**() -
  element-wise sine (using radians)

numVec.**cos**() -
  element-wise cosine (using radians)

numVec.**tan**() -
  element-wise tangent (using radians)

numVec.**asin**() -
  element-wise arcsine (in radians)

numVec.**acos**() -
  element-wise arccosine (in radians)

numVec.**atan**() -
  element-wise arctangent (in radians)

numVec.**diff**() TODO

numVec.**lag**()  TODO

numVec.**cut**()  TODO

numVec.**qcut**() TODO

#### Aggregation

numVec.**sum**([*skipNa*]) -
  return the sum of elements

numVec.**cuSum**([*skipNa*]) -
  return a vector containing cumulative sums

numVec.**mean**([*skipNa*]) -
  return the mean of the elements

numVec.**stdev**([*skipNa*]) -
  return the standard deviation of the elements

numVec.**var**([*skipNa*]) -
  return the variance of the elements

numVec.**describe**() TODO

numVec.**median**() TODO

numVec.**quantile**() TODO


## Boolean Vector

boolVec.**and**(*other*) -
  element-wise boolean "and"

boolVec.**or**(*other*) -
  element-wise boolean "or"

boolVec.**not**() -
  element-wise boolean negation

boolVec.**xor**(*other*) -
  element-wise boolean "exclusive or"

boolVec.**all**([*skipNa*]) -
  check whether all elements are true

boolVec.**any**([*skipNa*]) -
  check whether any element is true

boolVec.**sum**([*skipNa*]) -
  count the number of true elements

boolVec.**which**() -
  return the integer indices of the true elements


## String Vector

strVec.**nChar**() -
  return the number of characters in each string element

strVec.**charAt**(*index*) -
  retrieve the character at the given *index* for each string element

strVec.**trim**() -
  element-wise string trim

strVec.**strSlice**(*beginSlice*, [*endSlice*]) -
  element-wise string slicing

strVec.**substr**(*start*, [*length*]) -
  element-wise application of [String.prototype.substr](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substr)

strVec.**strIncludes**(*searchString*, [*position*]) -
  element-wise test for inclusion of a given search string

strVec.**startsWith**(*searchString*, [*position*]) -
  element-wise test for string prefix

strVec.**endsWith**(*searchString*, [*position*]) -
  element-wise test for string suffix

strVec.**strIndexOf**(*searchValue*, [*fromIndex*]) -
  element-wise application of [String.prototype.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf)

strVec.**strLastIndexOf**(*searchValue*, [*fromIndex*]) -
  element-wise application of [String.prototype.lastIndexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/lastIndexOf)

strVec.**regexMatch**(*regexp*) -
  return the string result from element-wise matching of *regexp*

strVec.**regexSearch**(*regexp*) -
  return the integer indices resulting from element-wise matching of *regexp*

strVec.**regexTest**(*regexp*) -
  return a boolean vector resulting element-wise application of
  [RegExp.prototype.test](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test)

strVec.**strReplace**(*regexp*, *newSubStr*) -
  element-wise application of [String.prototype.replace](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace)

strVec.**toLowerCase**() -
  convert each element to lowercase

strVec.**toUpperCase**() -
  convert each element to uppercase

strVec.**strJoin**(*separator*) -
  join all elements into a single string

#### Categorization

strVec.**setOrder**() TODO

strVec.**getOrder**()  TODO

strVec.**toCodes**()  TODO


## Date Vector

This dtype doesn't have any specialized methods yet, but all the equality,
ordering, and membership operations work as expected, comparing underlying
milliseconds since UNIX epoch instead of shallow object comparison.


## DataFrame

#### Preliminaries

df.**allDtype** -
  the overall dtype of this data frame if it's the same for all columns; null otherwise (read only)

df.**nRow()** -
  return the number of rows in this data frame

df.**nCol()** -
  return the number of columns in this data frame

df.**dtypes()** -
  return the dtype of each column

df.**colArray**([*returnCopy*]) -
  return an array of the underlying column vectors in this data frame

df.**colMap**() -
  return a map of the underlying column vectors in this data frame

df.**equals**(*other*, [*tolerance*]) -
  return true (scalar) if all column names and elements are equal up to numerical tolerance

df.**describe**() TODO

#### Conversion

df.**toObjArray**() -
  return an array of objects representing each row of the data frame

df.**toMatrix**([*includeHeader*]) -
  return a matrix (i.e. an array of row arrays) representing the data frame

df.**serialize**()  TODO

#### Column Names

df.**names**() -
  return the column names of this data frame

df.**setNames**(*names*) -
  return a new data frame with column names set to *names*

df.**rename**(*nameMap*)  TODO

df.**resetNames**() -
  return a new data frame with all column names reset

#### Missing Values

df.**isNa**() -
  return a boolean data frame indicating which elements are missing

df.**dropNa**() -
  return a data frame after dropping rows containing any missing values

df.**fillNa**() TODO

#### Subset Selection / Modification

df.**s**(*rowSelect*, [*colSelect*]) -
  return the subset selected by the given row and/or column selectors

df.**sMod**(*rowSelect*, *colSelect*, *values*)
  return a data frame with the selected subset modified to equal *values*

df.**loc**() TODO

df.**locMod**() TODO

df.**locIdx**() TODO

df.**c**(*colSelect*) -
  return the selected column

df.**cMod**(*colSelect*, *colValue*) -
  return a data frame with the selected column modified

df.**insertCol**(*colName*, *colValue*, [*index*]) -
  return a data frame with the given column inserted

df.**at**(*i*, *j*) -
  return the element at row *i* and column *j*

df.**locAt**(*cols*, *rowVal*, *j*) TODO

df.**head**([*n*]) -
  return a data frame of the first *n* rows

df.**tail**([*n*]) -
  return a data frame of the last *n* rows

df.**ifElse**(*cond*, *other*)  TODO

#### Column / Row Iteration

df.**mapCols**([*colSelect*], *func*) -
  return a data frame resulting from applying *func* to each column

df.**updateCols**([*colSelect*], *func*) -
  return a data frame resulting from updating each selected column using *func*

df.**mapRowObjects**(*func*, [*thisArg*]) -
  return the array result of applying *func* to each row object

df.**mapRowArrays**(*func*, [*thisArg*]) -
  return the array result of applying *func* to each row array

df.**mapRowVectors**(*func*, [*thisArg*]) -
  return the array result of applying *func* to each row vector

#### "Column Map" Shorthand

df.**query**(*func*)  TODO

df.**transform**(*func*)  TODO

df.**evalWith**(*func*)   TODO

#### Row Uniqueness

df.**unique**() -
  return a new data frame containing only unique rows

df.**nUnique**() -
  return the number of unique rows

df.**duplicated**([*keep*]) -
  return a boolean vector indicating which rows are duplicates

#### Grouping

df.**groupBy**()  TODO

df.**groupApply**(*colSelect*, *func*, [*colNames*]) -
  group by the selected columns and apply *func* to each group

#### Reshaping and Sorting

df.**transpose**([*preservedColName*], [*headerSelector*]) -
  return the result of transposing rows and columns

df.**sort**(*colSelect*, [*ascending*]) -
  return the result of sorting this data frame using the selected columns

df.**melt**()  TODO

df.**pivot**()  TODO

#### Joins

df.**join**(*other*, *how*, [*opts*]) -
  join this data frame with *other*

df.**semiJoin**() TODO

df.**antiJoin**() TODO

df.**orderedJoin**()  TODO  ?  like R data.table
