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
Methods marked "TODO" in the [[API Reference]] are currently unimplemented ideas.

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

// Use "melt" and "pivot" to reshape data
var df4 = jd.dfFromMatrixWithHeader([
  ['year', 'Q1', 'Q2', 'Q3', 'Q4'],
  [ 2010 ,  10 ,  12 ,  15 ,  18 ],
  [ 2011 ,  21 ,  23 ,  26 ,  28 ],
  [ 2012 ,  30 ,  33 ,  36 ,  39 ],
]);
var df5 = df4.melt('year').sort('year');
df5.p(20);
/*
DataFrame[nRow:12, nCol:3, allDtype:null]
     year  variable  value
 0:  2010        Q1     10
 1:  2010        Q2     12
 2:  2010        Q3     15
 3:  2010        Q4     18
 4:  2011        Q1     21
 5:  2011        Q2     23
 6:  2011        Q3     26
 7:  2011        Q4     28
 8:  2012        Q1     30
 9:  2012        Q2     33
10:  2012        Q3     36
11:  2012        Q4     39
*/
df5.pivot('variable', 'value').p();
/*
DataFrame[nRow:3, nCol:5, allDtype:number]
    year  Q1  Q2  Q3  Q4
0:  2010  10  12  15  18
1:  2011  21  23  26  28
2:  2012  30  33  36  39
*/

// You can use "toObjArray" or "toMatrix" to "export" data frame contents
df1.toObjArray()[0];    // { A: "a", B: 0, C: 1 }

// Also check out "pack" and "unpack" for JSON serialization
var jsonStr = JSON.stringify(df1.pack());
jd.unpack(JSON.parse(jsonStr)).equals(df1);   // true
```

This just scratches the surface.  The [[API reference]] provides more detail
about each function's behavior.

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

#### Tips

Much of this library was inspired by the helpful
[Learn JS Data](http://learnjsdata.com/)
guide, which demonstrates how to use [D3](https://d3js.org/) and
[lodash](https://lodash.com/) for data munging in JavaScript.
The functionality in jsdataframe is meant to make a lot of this easier,
but the following 2 topics from *Learn Js Data* are not currently in scope:

* [Reading in Data](http://learnjsdata.com/read_data.html)

  The recommendation here is to use
  [D3 CSV functionality](https://github.com/mbostock/d3/wiki/CSV#parse)
  to parse CSV files.  After parsing via `d3.csv.parse`, you can easily
  transform the data to a data frame via `jd.dfFromObjArray`.
  Alternatively, you can use `d3.csv.parseRows` to return a "matrix"
  that can be converted to a data frame via `jd.dfFromMatrixWithHeader` or
  `jd.dfFromMatrix` while preserving column order.

  Jsdataframe version 0.2.0 also adds support for JSON serialization through
  `vector.pack`, `df.pack`, and `jd.unpack`.  We hope to publish some
  R and Python code in the future to convert to and from data frames in R
  or Python Pandas through JSON.

* [Working with Time](http://learnjsdata.com/time.html)

  D3 has some nice
  [time and interval functionality](https://github.com/mbostock/d3/wiki/Time).
  Another popular option is [Moment.js](http://momentjs.com/).
  Once you've converted elements into valid JavaScript Dates, a
  jsdataframe vector with "date" dtype can be used for comparison,
  sorting, and membership operations as expected.

If you're looking to perform "vectorized" operations that jsdataframe
hasn't defined specialized functions for, you can always use the
[Array.prototype adaptations](https://github.com/osdat/jsdataframe/wiki/Base-Vector#array-proto-adaptations)
for general functionality like `vector.map`, `vector.reduce`,
`vector.filter`, etc.  These work like the Array versions, but for the
case of `vector.map` you get back a vector rather than an array.
The `vector.combine` method is also helpful for executing custom
binary operations (or even higher-arity operations).

See the [[API Reference]] for more details about every function.
