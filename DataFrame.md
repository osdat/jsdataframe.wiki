
# DataFrame

## <a name="preliminaries"></a>Preliminaries

df.**allDtype**
* The overall dtype of this data frame if it's the same for all columns;
null if the columns have different dtypes
* *Do not modify*

df.**nRow**()
* Returns the number of rows in this data frame

df.**nCol**()
* Returns the number of columns in this data frame

df.**dtypes**()
* Returns the dtype of each column
* The result is structured as a data frame with a "colName" column for
the column names and a "dtype" column for the corresponding dtypes

df.**colArray**()
* Returns an array of all the underlying column vectors in this data frame
in the order in which they occur.

df.**colMap**()
* Returns the underlying column vectors in this data frame as an object
(with null prototype) mapping column names to corresponding vectors.
If there are duplicate column names, only the first occurrence is returned.
Any null column names are excluded.

df.**equals**(*other*, [*tolerance*])
* Returns true (scalar) if *other* is a data frame with identical column
names and column vectors as determined by testing `vector.equals` on
every pair of columns.
* Even if all the column contents are the same, `equals` will return false
if the column names are different.  One easy way to check for equality
while ignoring column names is to use
`df.resetNames().equals(other.resetNames())`
* *tolerance* - a number representing the maximum absolute difference between
numerical elements for them to still be considered equal.  The default
is 1e-7.

df.**describe**() TODO

## <a name="conversion"></a>Conversion

df.**toObjArray**()
* Returns an array of objects representing each row of the data frame.
Each object maps each column name to its corresponding value in the row.
If this data frame has duplicate column names, only the first occurrence
of the column is used.  Any null column names are excluded.
* The returned array and all of its row object elements can be modified
without affecting the original data frame

df.**toMatrix**([*includeHeader*])
* Returns a matrix (i.e. an array of row arrays) representing the data frame
* *includeHeader* - is an optional boolean (default false) determining
whether to include the column names themselves as the first row in the
resulting matrix
* The returned array and all of its row array elements can be modified
without affecting the original data frame

df.**pack**()
* Returns an object representation of this data frame that can be safely
serialized to JSON.  The details of the representation should not be
depended on.  Use `jd.unpack` to recreate the data frame.


## <a name="column-names"></a>Column Names

df.**names**()
* Returns a string vector containing the column names of this data frame.
The length of the string vector will be equal to `df.nCol()`.

df.**setNames**(*names*)
* Returns a new data frame containing the same column content but with
column names set to *names*
* *names* will be converted to a string vector if necessary.  An error will
be throw if the length of *names* does not match the number of columns.

df.**rename**(*nameMap*)  TODO

df.**resetNames**()
* Returns a new data frame with all column names reset to the sequence
"c0", "c1", "c2", etc.

## <a name="missing-values"></a>Missing Values

df.**isNa**()
* Returns a boolean data frame indicating which elements are missing
(true for missing elements and false for non-missing).

df.**dropNa**()
* Returns the data frame resulting from dropping all the rows in this data
frame that contain one or more missing values.

df.**fillNa**() TODO

## <a name="subset-select-mod"></a>Subset Selection / Modification

df.**s**(*rowSelect*, [*colSelect*])
* Returns the subset selected by the given row and column selectors.
* *rowSelect* - can be either boolean-based or integer-based.  Follows
the same logic as the *selector* argument in `vector.s`.  If null or
undefined, all rows are selected.
* *colSelect* - can use boolean indexing, integer indexing, ByDtype indexing,
or column name lookup.
  * Boolean and integer indexing behave analogously to *rowSelect*
  * ByDtype indexing is facilitated via `jd.byDtype` and selects columns based
  on their dtypes
  * Column name lookup can be facilitated by a string vector, array of strings,
  string scalar, range of strings, range concatenation, or exclusion of one
  of the above.  Any unrecognized column name will cause an error to be thrown.
  If this data frame has duplicate column names, all occurrences will be
  selected when referenced via column name lookup.
  * If null or undefined, all columns are selected
* This method always returns a data frame, even if only 1 column or cell
is selected.  Use `df.c` to retrieve a single column as a vector, or use
`df.at` to retrieve the scalar value of a single cell.

df.**sMod**(*rowSelect*, *colSelect*, *values*)
* Returns a data frame with the selected subset modified to equal *values*
* *rowSelect* - can be either boolean-based or integer-based.  Follows
the same logic as `df.s`.  If null or undefined, all rows are selected.
* *colSelect* - can use boolean indexing, integer indexing, ByDtype indexing,
or column name lookup.  Follows the same logic as `df.s`, but selecting
a column more than once will cause an error to be thrown.
* *values* - can be either a data frame or a scalar value.  If a data frame,
it must have the same dimensions as the selection specified by
*rowSelect* and *colSelect*.  If a scalar value, it will be repeated
across the entire selection.  In both cases, the *values* must
have dtypes consistent with the selected subset being replaced.

df.**loc**()  TODO  create "lookupInd" method to return matching indices for vector too

df.**locMod**()  TODO

df.**locIdx**() TODO

df.**c**(*colSelect*)
* Returns the column vector selected by *colSelect*, which can be either an
integer representing the column index or a string representing the column name
* If *colSelect* is an integer, the value can range from -N through (N-1),
inclusive, where N is the size of this vector.  All other values are out
of range.  Negative values indicate an offset from the end of the vector.
* If *colSelect* is a string, it must match a column name in this data frame
or else an error will be thrown.  If there are duplicate occurrences of the
column name, the first occurrence will be used.

df.**cMod**(*colSelect*, *colValue*)
* Returns a data frame with the selected column modified
* *colSelect* - follows the same logic as `df.c` to specify a single
column to modify
* *colValue* - can be a vector, array, or scalar.  If the length of
*colValue* is not 1, it must match the number of rows in this data frame.

df.**insertCol**(*colName*, *colValue*, [*index*])
* Returns a data frame with the given column inserted
* *colName* - should be a string specifying the name of the inserted column
* *colValue* - can be a vector, array, or scalar.  If the length of
*colValue* is not 1, it must match the number of rows in this data frame.
* *index* - integer index to insert the new column at, following the same
logic as the first argument of
[Array.prototype.splice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice).
By default the column will be inserted at the end of the data frame.

df.**at**(*i*, *j*)
* Returns the element at row *i* and column *j*
* *i* - must be an integer, or an array or vector containing a single integer
element.  *i* can be any integer from -N through (N-1), inclusive, where N is
the number of rows.  All other values of *i* are out of range.
Negative values of *i* indicate an offset from the end of the data frame,
with -1 representing the last row.
* *j* - has the same specification as *colSelect* in `df.c`

df.**locAt**(*lookupCols*, *lookupKey*, *colSelect*)
* Returns a single element retrieved via key lookup.  Currently
*lookupCols* must refer to a single column, with *lookupKey* as the
scalar lookup value.  The first occurrence of the lookup key in the
lookup column determines the row.  Accordingly, this method can currently be
thought of as shorthand for:
<code>df.at(df.c(lookupCols).indexOf(lookupKey),&nbsp;colSelect)</code>
except for the fact that this method will throw an error if lookup fails.
* *colSelect* - has the same specification as *colSelect* in `df.c`

df.**head**([*n*])
* Returns a data frame of the first *n* rows
* *n* - must be an integer (default 6).  If negative, the result will
include all elements except for the last abs(n) elements.

df.**tail**([*n*])
* Returns a data frame of the last *n* rows
* *n* - must be an integer (default 6).  If negative, the result will
include all elements except for the first abs(n) elements.

df.**ifElse**(*cond*, *other*)  TODO

## <a name="column-row-iteration"></a>Column / Row Iteration

df.**mapCols**([*colSelect*], *func*)
* Returns a data frame resulting from applying *func* to each column
* *colSelect* - an optional column selector following the same logic as
`df.s`.  If *colSelect* is specified, only the selected columns will be
returned.  By default all columns will be returned.
* *func*(*colVector*, *colName*, *colIndex*, *resultIndex*) - the function
applied to each selected column
  * *colVector* - the column vector
  * *colName* - the column name (either a string or null)
  * *colIndex* - an integer representing the position of the column
  * *iteration* - an integer representing which iteration of *func*
  calls we're in, starting with 0 for the first call.  *func* is called
  once for each column selected by *colSelect* in order
* *func* should return either a vector, array, or scalar which will be
converted into a column vector in the resulting output data frame.
All the outputs of *func* must have the same length in the resulting
data frame or else an error will be thrown.

df.**updateCols**([*colSelect*], *func*)
* Returns a data frame resulting from updating each selected column using *func*
* *colSelect* - an optional column selector following the same logic as
`df.s`, but selecting a column more than once will cause an error to be thrown.
If *colSelect* is specified, only the selected columns will be
updated using *func*, but the result will still contain both updated
and non-updated columns in their original order.  If *colSelect* is not
specified, the result will be identical to calling `df.mapCols` with
*colSelect* unspecified.
* *func* - has the same signature as *func* in `df.mapCols`.  If the length
of the output of *func* is not 1, it must match the length of all
non-updated columns or else an error will be thrown.

df.**mapRowObjects**(*func*, [*thisArg*])
* Returns the array result of applying *func* to each row object.
This is effectively shorthand for
<code>df.toObjArray().map(func,&nbsp;thisArg)</code>
* *func* - a function with the same signature as the first argument of
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
* *thisArg* - passed as the second argument to
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

df.**mapRowArrays**(*func*, [*thisArg*])
* Returns the array result of applying *func* to each row array.
This is effectively shorthand for
<code>df.toMatrix().map(func,&nbsp;thisArg)</code>
* *func* - a function with the same signature as the first argument of
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
* *thisArg* - passed as the second argument to
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

df.**mapRowVectors**(*func*, [*thisArg*])
* Returns the array result of applying *func* to each row vector.
This is very similar to `df.mapRowArrays`, except each row array will
be wrapped in a vector with the same dtype as `df.allDtype`, provided it
isn't null.
* Throws an error if `df.allDtype` is null, which is the case for data frames
containing columns with different dtypes.  This method is only valid for
data frames containing columns all of the same dtype.
* *func* - a function with the same signature as the first argument of
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
* *thisArg* - passed as the second argument to
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

df.**mapRowDfs**(*func*, [*thisArg*])
* Returns the array result of applying *func* to each row data frame
* Follows the same logic as `df.mapRowObjects`, except each row will be
represented as a 1-row data frame when passed to *func*.

## "Column Map" Shorthand

df.**query**(*func*)  TODO

df.**transform**(*func*)  TODO

df.**evalWith**(*func*)   TODO

## <a name="row-uniqueness"></a>Row Uniqueness

df.**unique**()
* Return a new data frame containing only unique rows.  The resulting
order of rows will be consistent with removing all duplicate occurrences
after the first unique occurrence.  Missing values are treated just like
any other element in determining uniqueness.
* Throws an error if any column in this data frame has "object" dtype

df.**nUnique**()
* Return the number of unique rows in this data frame
* Throws an error if any column in this data frame has "object" dtype

df.**duplicated**([*keep*])
* Return a boolean vector indicating which rows are duplicates.
Unique rows are marked false while duplicates are marked true depending
on the value of *keep*
* *keep* - must be one of 3 values:
  * "first" (string): marks duplicates as true except for the first occurrence.
  This is the default.
  * "last" (string): marks duplicates as true except for the last occurrences
  * false (boolean): marks all duplicates as true
* Throws an error if any column in this data frame has "object" dtype

## <a name="grouping"></a>Grouping

df.**groupBy**()  TODO

df.**groupApply**(*colSelect*, *func*, [*colNames*])
* Returns the data frame resulting from grouping by the selected columns,
applying *func* to each group, and row-concatenating the results
* *colSelect* - selector for specifying the group key columns to group by.
Follows the same logic as `df.s`, but selecting a column more than once
will cause an error to be thrown.  An error will also be thrown if any of
the group key columns has "object" dtype.
* *func*(*groupSubset*, *groupKey*) - the function applied to each group
  * *groupSubset* - a data frame containing the subset of all non-key
  columns belonging to this group.  The order of the rows within each
  group is the same as the order in the original data frame.
  * *groupKey* - a 1-row data frame containing the group key column
  values for this group
* *func* should return either a data frame, vector, array, scalar, or
undefined.  Each result will be row-concatenated after prepending the
group key columns to form the final combined data frame.
If *func* returns undefined for a group, that group will be dropped
from the final result.  All other return values must imply the same
number of columns in the result, or else an error will be thrown.
In particular, data frame return values can have a variable number of
rows, but the number of columns must be the same and must match the
length of any vector or array return values.
Vectors and arrays are interpreted as single rows in the combined
result.
* *colNames* - an optional string vector or array of column names to use
for the non-key columns returned by *func*.  If *func* returns data frames
all with consistent names then the *colNames* argument is unnecessary since
the resulting column names will be preserved according to the logic of
`jd.rowCat`.  On the other hand, if *func* returns only arrays, vectors,
or scalars, then the resulting column names will be null by default, so
*colNames* is a convenient way to specify more meaningful names.
If specified, *colNames* must have the same length as the number of columns
implied by each value returned by *func*.

## <a name="reshaping-and-sorting"></a>Reshaping and Sorting

df.**transpose**([*preservedColName*], [*headerSelector*])
* Returns the result of transposing rows and columns
* *preservedColName* - an optional string specifying the name of a
column created to preserve the original column names.  This column will
be inserted as the first column of the transposed data frame.
If undefined (the default) or null, the transposed data frame will not
contain the original column names.
* *headerSelector* - an optional integer or string representing the column
to use as column names for the transposed data frame.  The selected column
will not show up as a row in the values themselves.  If undefined
(the default), the transposed data frame will use auto-generated column
names instead.  The allowable values for *headerSelector* follow the same
logic as "colSelect" in `df.c`.

df.**sort**(*colSelect*, [*ascending*])
* Returns the result of sorting this data frame using the selected columns.
Any ties in row ordering will be resolved by preserving the relative order
of row occurrence within the original data frame (ensuring a
[stable](https://en.wikipedia.org/wiki/Sorting_algorithm#Stability)
sort).
* *colSelect* - selector for specifying which columns to sort by (as well as
the column priority sequence).  Follows the same logic as `df.s`, but selecting
a column more than once will cause an error to be thrown.  An error will
also be thrown if any of the selected sort columns have "object" dtype.
* *ascending* - either a boolean (default true) or an array/vector of
booleans representing the sort order for each sort column.  In the
array/vector case, the length must match the number of selected columns.

df.**melt**(*idVars*, [*varName*], [*valueName*])
* "Unpivots" a data frame from wide format to long format using the specified
*idVars* as the identifier columns.  All columns not included in *idVars*
will be considered value variables to unpivot.
* *idVars* - can use boolean indexing, integer indexing, ByDtype indexing,
or column name lookup.  Uses the same selector logic as *colSelect* in
`df.sMod`.
* *varName* - a string representing the column name to use for the
resulting "variable" column.  Defaults to "variable".
* *valueName* - a string representing the column name to use for the
resulting "value" column.  Defaults to "value".

df.**pivot**(*pivotCol*, *valueCol*, [*opts*])
* Pivots a data frame based on a "column pivot" column and a "value" column.
This can be used to effectively reverse a "melt" operation.  An optional
subset of variables can be selected as *idVars*, and an *aggFunc* can
also be specified to perform aggregation when required.
* *pivotCol* - represents the single column to pivot by, specified in the same
possible ways as *colSelect* in `df.c`.  The values in this
column will end up being the columns in the pivot result.
* *valueCol* - represents the single column to use for populating values in
the result, specified in the same possible ways as *colSelect* in `df.c`.
* *opts* - an optional object with the following allowable properties:
  * *idVars* - a subset of variables to keep as id variables (for the rows),
  specified in the same way as `df.melt`.  By default, all columns other
  than *pivotCol* and *valueCol* are kept.
  * *aggFunc* - a function used to aggregate values.  It should accept a
  vector of one or more values and return a scalar result.  When unspecified,
  every resulting pivot cell is expected to correspond to no more than one
  value, or else an error will be thrown.
  * *fillValue* - an optional value to replace missing values with

## <a name="joins"></a>Joins

df.**join**(*other*, *how*, [*opts*])
* Joins this data frame with *other* using the key columns specified in *opts*.
The result will contain the key columns first (using the column names from
this data frame), then the remaining columns of this data frame, and then
the remaining columns of *other*.  The dtypes of the key columns must
match between this data frame and *other*, and none of the key columns
can have "object" dtype.
* *other* - must be a data frame; considered the "right" side of the join
* *how* - must be one of the following strings:
  * "inner" - for inner joins
  * "left" - for left outer joins
  * "right" - for right outer joins
  * "outer" - for full outer joins
* *opts* - an optional object with the following allowable properties:
  * *by* - represents the key columns to join by
    * *by* can be a string vector, array, or scalar of column names.
    The names must be uniquely present in both data frames, or else an
    error will be thrown.
    * *by* can alternatively be an object with keys representing column names
    for this data frame and values representing the corresponding column
    names in *other* to join by
    * If *by* is specified, then *leftBy* and *rightBy* must not be specified
    * If *leftBy* and *rightBy* are specified, then *by* must not be specified
    * If *by*, *leftBy*, and *rightBy* are all unspecified, the default
    behavior is to join by all column names present in both data frames
  * *leftBy* - a column selector like *colSelect* in `df.s` specifying
  key columns in this data frame to join by.  Selecting a column more
  than once will cause an error to be thrown.
  * *rightBy* - a column selector like *leftBy* specifying the
  corresponding key columns in *other* to join by.  The number of
  selected columns must match the number selected by *leftBy*.
  * *leftSuffix* - a string (default "\_x") that's appended to the name
  of any non-key column in this data frame that's also present in *other*
  in order to disambiguate the column names
  * *rightSuffix* - a string (default "\_y") used like *leftSuffix* but
  for disambiguating columns in *other*
  * *indicator* - boolean (default false) specifying whether to add a
  column named "\_join" to the end of the result.  This column
  has string dtype and takes on value "leftOnly" for rows coming only from
  the left side of the join, "rightOnly" for rows coming only from the right
  side, and "both" for rows merged from both sides.
* Unlike in SQL, missing (null) values act just like any other value
when encountered as join keys

df.**semiJoin**() TODO

df.**antiJoin**() TODO

df.**orderedJoin**()  TODO  ?  like R data.table
