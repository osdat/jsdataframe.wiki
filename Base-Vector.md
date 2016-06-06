
# Base Vector

This section describes methods that are available for vectors of all dtypes (except for "object" dtype in some cases mentioned explicitly below).

vector.**dtype**
* The dtype of this vector
* *Do not modify*

vector.**values**
* The underlying array for this vector
* *Do not modify*

vector.**size()**
* Returns the number of elements in the vector

## <a name="conversion"></a>Conversion

vector.**toArray**()
* Returns an Array copy of the vector's contents

vector.**toDtype**(*dtype*)
* Returns a new vector with all values coerced to the given *dtype*.  If the
requested *dtype* is the same as the vector's current dtype, this vector is
simply returned as is.

vector.**pack**()
* Returns an object representation of this vector that can be safely
serialized to JSON.  The details of the representation should not be
depended on.  Use `jd.unpack` to recreate the vector.

## <a name="missing-values"></a>Missing Values

vector.**isNa**()
* Returns a boolean vector that's true for every missing element and false
everywhere else

vector.**dropNa**()
* Returns a new vector with all missing values removed

vector.**replaceNa**(*value*)
* Returns a new vector with all missing values replaced by the given *value*
* *value* is coerced to the dtype of this vector before being assigned

vector.**fillNa**() TODO

## <a name="subset-select-mod"></a>Subset Selection / Modification

vector.**s**(*selector*)
* Returns a vector subset based on the *selector*
* *selector* - can be either boolean-based or integer-based
  * If boolean-based, it must be a boolean vector or array of the same length
  as this vector.  All true elements will be selected.
  * If integer-based, it must be a vector, array, scalar, range, range
  concatenation, or exclusion containing only integer values.  These
  values will represent the integer indices of elements to select, and
  they can be negative to indicate an offset from the end of the vector.
* This method always returns a vector, even if only 1 element is selected.
Use `vector.at` instead to retrieve a single scalar element

vector.**sMod**(*selector*, *values*)
* Returns a modified vector with the selected subset replaced by *values*.
* *selector* - has the same specification as `vector.s`
* *values* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *values* differs from this vector,
an error will be thrown.
If the length of *values* is different from 1, it must match the length of
the selection (i.e. the length of `vector.s(selector)`) in order to
unambiguously replace each selected value.

vector.**at**(*i*)
* Returns the element at integer index *i*.
* *i* - must be an integer, or an array or vector containing a
single integer element
* *i* can be any integer from -N through (N-1), inclusive, where N is
the size of this vector.  All other values of *i* are out of range.
Negative values of *i* indicate an offset from the end of the vector,
with -1 representing the last element.

vector.**locIdx**(*lookupKeys*) TODO
* Returns a vector of integer indices where the *lookupKeys* are located
* Throws an error if this vector has "object" dtype

vector.**head**([*n*])
* Returns a vector of the first *n* elements
* *n* - must be an integer (default 6).  If negative, the result will
include all elements except for the last abs(n) elements.

vector.**tail**([*n*])
* Returns a vector of the last *n* elements
* *n* - must be an integer (default 6).  If negative, the result will
include all elements except for the first abs(n) elements.

vector.**ifElse**(*cond*, *other*)
* Selects elements from this vector or *other* based on the *cond* boolean
vector.  If an element of *cond* is:
  * true - the corresponding element of this vector will be used
  * false - the corresponding element of *other* will be used
  * missing - the resulting element will be missing
* *cond* - must be a boolean vector or array of the same length as this vector
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.  The length of *other* must be either 1 or the same
length as this vector.

vector.**ex**()
* Turns a vector into an exclusion for opposite selection

## <a name="array-proto-adaptations"></a>Array.prototype Adaptations

vector.**map**(*callback*, [*thisArg*])
* Returns a vector with the results of applying the callback to each element.
The arguments behave the same as
[Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
* The dtype is inferred and will default to this vector's dtype if inference
is inconclusive for all values.

vector.**reduce**(*callback*, [*initialValue*])
* Wrapper for
[Array.prototype.reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)

vector.**reduceRight**(*callback*, [*initialValue*])
* Wrapper for
[Array.prototype.reduceRight](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/ReduceRight)

vector.**findIndex**(*callback*, [*thisArg*])
* Wrapper for
[Array.prototype.findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex),
which will be polyfilled if not found

vector.**indexOf**(*searchElement*)
* Optimized alternative to
[Array.prototype.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
that uses hash-based lookup for all dtypes other than "object".  For "object"
dtype, this method just wraps Array.prototype.indexOf

vector.**sort**([*compareFunction*])
* Return a new vector with the result of sorting this vector.
The behavior is similar to
[Array.prototype.sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
except that a new vector is returned, leaving the original vector unmodified,
and also the natural order of the vector's elements is used by default,
so for example number vectors are sorted numerically, not as strings.

vector.**reverse**()
* Return a new vector with the result of reversing this vector.
The behavior is the same as
[Array.prototype.reverse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)
except for the fact that a new vector is returned and the original vector
is left unmodified.

vector.**filter**(*callback*, [*thisArg*])
* Returns a vector of all elements for which *callback* returns truthy.  The
arguments behave the same as
[Array.prototype.filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter).
* The dtype of the resulting vector will be the same as this vector

vector.**strJoin**([*separator* = ','])
* Returns the result of applying
[Array.prototype.join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
to join all elements in this vector into a string

vector.**combine**(...*vargs*, *func*)
* Returns a vector resulting from applying *func* to the respective elements
of this vector and all the *vargs*.  In other words, *func* will be applied
to all the first elements of this vector and the *vargs*, and then to the
second elements, etc, with all results returned in a new vector.
* *vargs* - can be one or more vectors, arrays, or scalars.  The lengths
of this vector and all vargs must be the same when not equal to 1.
All length 1 vargs (including scalars) will be repeated across all
applications of *func*.
* This method has no direct Array.prototype equivalent but can be thought
of as an extension of Array.prototype.map to operate on multiple arrays/vectors

## <a name="comparison"></a>Comparison

All the comparisons below use the natural order of the vector's dtype.
For all of the element-wise comparisons, a missing value in either side
(or both sides) of the comparison results in a missing value for that
element.  If the vectors to compare have different dtypes, the resulting
vector will consist entirely of missing values.

A note on vectors with "object" dtype:
Due to the difficulty in testing deep equality and custom inequality for
arbitrary objects in JavaScript, inequality comparison of vectors with
"object" dtype should be avoided.  `eq` and `neq` are just based on
element-wise shallow equality (`===`) for non-missing values.

vector.**eq**(*other*)
* Returns a boolean vector resulting from element-wise equality comparison.
Equality is evaluated correctly according to the dtype, so for example
date vectors check for deep equality (via the underlying `getTime` value).
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.

vector.**neq**(*other*)
* Returns a boolean vector resulting from element-wise non-equality comparison.
This is just the boolean negation of `eq`.
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.

vector.**lt**(*other*)
* Returns a boolean vector resulting from element-wise less than
(i.e. vector < other)
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.

vector.**gt**(*other*)
* Returns a boolean vector resulting from element-wise greater than
(i.e. vector > other)
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.

vector.**lte**(*other*)
* Returns a boolean vector resulting from element-wise less than or equal to
(i.e. vector <= other)
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.

vector.**gte**(*other*)
* Returns a boolean vector resulting from element-wise greater than or equal to
(i.e. vector >= other)
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.

vector.**between**(*lower*, *upper*, [*inclusive*]) TODO
* Returns a boolean vector resulting from element-wise between comparison
(i.e. lower <= vector <= upper), inclusive by default
* *lower* and *upper* can be a vector, array, or scalar.  If not a vector,
the dtype be inferred.
* *inclusive* - if false, the comparison will be exclusive
(i.e. lower < vector < upper).  The default is true.

vector.**equals**(*other*, [*tolerance*])
* Returns true (scalar) if all elements are equal up to the given *tolerance*
(for comparison of number dtype only); otherwise returns false (scalar).
The method will return false if *other* isn't a vector, or if it has
a different length or dtype than this vector.  Unlike the element-wise
comparison operators above, missing values compare to themselves equally.
* *tolerance* - a number representing the maximum absolute difference between
numerical elements for them to still be considered equal.  The default
is 1e-7.
* For vectors of "object" dtype, shallow equality is performed as if
with `===`, except NaN elements in the same location are
considered equal (unlike `===`)

## <a name="order-based"></a>Order-based

vector.**min**([*skipNa*])
* Returns the element with minimum value
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be missing (i.e. NaN for "number" dtype and null for all other dtypes).
* If the vector has no non-missing values, the result will be missing

vector.**max**([*skipNa*])
* Returns the element with maximum value
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be missing (i.e. NaN for "number" dtype and null for all other dtypes).
* If the vector has no non-missing values, the result will be missing

vector.**cuMin**([*skipNa*])
* Returns a vector containing the cumulative minimum values
* *skipNa* - a boolean with true (the default) causing missing values to
result in a missing output only where they occur, leaving the running minimum
intact for subsequent elements.  If false, any missing element will cause
all subsequent elements to be missing.

vector.**cuMax**([*skipNa*])
* Returns a vector containing the cumulative maximum values
* *skipNa* - a boolean with true (the default) causing missing values to
result in a missing output only where they occur, leaving the running maximum
intact for subsequent elements.  If false, any missing element will cause
all subsequent elements to be missing.

vector.**idxMin**([*skipNa*])
* Returns the integer index of the first occurrence of the minimum element
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.
* If the vector has no non-missing values, the result will be NaN

vector.**idxMax**([*skipNa*])
* Returns the integer index of the first occurrence of the maximum element
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.
* If the vector has no non-missing values, the result will be NaN

vector.**pMin**(*other*)
* Returns the vector result of taking element-wise minimums
between this vector and other.  Missing values in either input
result in corresponding missing values in the output.
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.

vector.**pMax**(*other*)
* Returns the vector result of taking element-wise maximums
between this vector and other.  Missing values in either input
result in corresponding missing values in the output.
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.

vector.**clip**(*lower*, *upper*)
* Returns a vector with element-wise clipping of values outside the
range given by lower and upper.  The result will be equivalent to
`vector.pMax(lower).pMin(upper)` provided *lower* <= *upper* for every element.
* *lower* and *upper* can be a vector, array, or scalar.  If not a vector,
the dtype will be inferred.  If *lower* or *upper* result in a dtype
different from this vector, an error will be thrown.  An error will also
be thrown if *lower* > *upper* for any element.
* Any missing element in *lower* or *upper* will cause the clipping logic
to be skipped for that side of the range.  In fact, setting *lower* or
*upper* to null makes that whole side of the range unbounded.

vector.**rank**() TODO

## <a name="membership"></a>Membership

vector.**contains**(*value*)
* Returns a boolean (scalar) indicating whether this vector contains *value*
* *value* - should be a scalar compatible with this vector's dtype

vector.**isIn**(*values*)
* Returns a boolean vector indicating whether each element is contained in
*values*.  Missing values are treated just like any other element.
* *values* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.
* Throws an error if this vector has "object" dtype

vector.**valueCounts**()
* Returns a data frame containing each unique element (in a column named
'value') along with its count (in a column named 'count').
Missing values are counted just like any other element.
* Throws an error if this vector has "object" dtype

vector.**unique**()
* Returns a new vector containing only the unique elements.  The resulting
order of elements will be consistent with removing all duplicate occurrences
after the first unique occurrence.  Missing values are treated just like
any other element.
* Throws an error if this vector has "object" dtype

vector.**nUnique**()
* Returns the number of unique elements in this vector
* Throws an error if this vector has "object" dtype

vector.**duplicated**([*keep*])
* Returns a boolean vector indicating which elements are duplicates.
Unique values are marked false while duplicates are marked true depending
on the value of *keep*
* *keep* - must be one of 3 values:
  * "first" (string): marks duplicates as true except for the first occurrence.
  This is the default.
  * "last" (string): marks duplicates as true except for the last occurrences
  * false (boolean): marks all duplicates as true
* Throws an error if this vector has "object" dtype

vector.**replace**()  TODO

vector.**describe**()  TODO

## <a name="set-operations"></a>Set Operations

vector.**union**(*other*)
* Returns the union of this vector and *other*.  Duplicate entries are dropped.
* Throws an error if this vector has "object" dtype
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.

vector.**intersect**(*other*)
* Returns the intersection of this vector and *other*.
Duplicate entries are dropped.
* Throws an error if this vector has "object" dtype
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.

vector.**setdiff**(*other*)
* Returns the set difference between this vector and *other*.
The result is a vector of all elements that aren't in *other*, with
duplicate entries dropped.
* Throws an error if this vector has "object" dtype
* *other* - can be a vector, array, or scalar.  If not a vector, the dtype
will be inferred.  If the resulting dtype of *other* differs from this vector,
an error will be thrown.

## Index Caches

TODO
