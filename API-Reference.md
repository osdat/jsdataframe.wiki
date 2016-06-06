
# API Reference

Overview Sections:
* [General Functions](#general-functions)
* [Base Vector](#base-vector)
* [Number Vector](#number-vector)
* [Boolean Vector](#boolean-vector)
* [String Vector](#string-vector)
* [Date Vector](#date-vector)
* [Data Frame](#data-frame)

The documentation below provides a summary of the entire jsdataframe API.
Click any of the headings below to see more detailed descriptions.

## <a name="general-functions"></a>[[General Functions]]

#### [[Vector Creation|General Functions#vector-creation]]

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

#### [[DataFrame Creation|General Functions#dataframe-creation]]

jd.**df**(*columns*, [*colNames*]) -
  create a data frame with the given columns and column names

jd.**dfFromObjArray**(*objArray*, [*colOrder*]) -
  create a data frame from an array of objects representing rows

jd.**dfFromMatrix**(*matrix*, [*colNames*]) -
  create a data frame from a matrix (i.e. an array of row arrays)

jd.**dfFromMatrixWithHeader**(*matrix*) -
  variation of `jd.dfFromMatrix` that treats the first row of the matrix as a column header

#### [[Conversion|General Functions#conversion]]

jd.**unpack**(*obj*) -
  unpack a "packed" jsdataframe object to finish deserialization

#### [[Concatenation|General Functions#concatenation]]

jd.**vCat**(...*args*) -
  concatenate vectors, arrays, and/or scalars into a single vector

jd.**colCat**(...*args*) -
  concatenate data frames, vectors, arrays, and/or scalars by column into a single data frame

jd.**rowCat**(...*args*) -
  concatenate data frames, vectors, arrays, and/or scalars by row into a single data frame

jd.**strCat**(...*args*) -
  element-wise string concatenation of vectors, arrays, and/or scalars

#### [[Selection Support|General Functions#selection-support]]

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

#### [[Printing|General Functions#printing]]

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


## <a name="base-vector"></a>[[Base Vector]]

vector.**dtype** -
  the dtype of this vector (read only)

vector.**values** -
  the underlying array for this vector (read only)

vector.**size()** -
  return the number of elements in the vector

#### [[Conversion|Base Vector#conversion]]

vector.**toArray**() -
  return an Array copy of the vector's contents

vector.**toDtype**(*dtype*) -
  return a new vector with all values coerced to the given dtype

vector.**pack**() -
  return an object representation of this vector that can be safely
  serialized to JSON

#### [[Missing Values|Base Vector#missing-values]]

vector.**isNa**() -
  return a boolean vector that's true for every missing element

vector.**dropNa**() -
  return a new vector with all missing values removed

vector.**replaceNa**(*value*) -
  return a new vector with all missing values replaced by the given value

vector.**fillNa**()  TODO


#### [[Subset Selection / Modification|Base Vector#subset-select-mod]]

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

#### [[Array.prototype Adaptations|Base Vector#array-proto-adaptations]]

vector.**map**(*callback*, [*thisArg*]) -
  return a vector with the results of applying the callback to each element

vector.**reduce**(*callback*, [*initialValue*]) -
  wrapper for Array.prototype.reduce

vector.**reduceRight**(*callback*, [*initialValue*]) -
  wrapper for Array.prototype.reduceRight

vector.**findIndex**(*callback*, [*thisArg*]) -
  wrapper for Array.prototype.findIndex

vector.**indexOf**(*searchElement*) -
  optimized alternative to Array.prototype.indexOf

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


#### [[Comparison|Base Vector#comparison]]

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

#### [[Order-based|Base Vector#order-based]]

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

#### [[Membership|Base Vector#membership]]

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

vector.**replace**()  TODO

vector.**describe**()  TODO

#### [[Set Operations|Base Vector#set-operations]]

vector.**union**(*other*) -
  return the union of this vector and *other*

vector.**intersect**(*other*) -
  return the intersection of this vector and *other*

vector.**setdiff**(*other*) -
  return the set difference between this vector and *other*

#### Index Caches

TODO


## <a name="number-vector"></a>[[Number Vector]]

#### [[Operators|Number Vector#operators]]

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

#### [[Unary Functions|Number Vector#unary-functions]]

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

#### [[Aggregation|Number Vector#aggregation]]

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


## <a name="boolean-vector"></a>[[Boolean Vector]]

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


## <a name="string-vector"></a>[[String Vector]]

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


## <a name="date-vector"></a>Date Vector

This dtype doesn't have any specialized methods yet, but all the equality,
ordering, and membership operations work as expected, comparing underlying
milliseconds since UNIX epoch instead of shallow object comparison.


## <a name="data-frame"></a>[[DataFrame]]

#### [[Preliminaries|DataFrame#preliminaries]]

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

#### [[Conversion|DataFrame#conversion]]

df.**toObjArray**() -
  return an array of objects representing each row of the data frame

df.**toMatrix**([*includeHeader*]) -
  return a matrix (i.e. an array of row arrays) representing the data frame

df.**pack**() -
  return an object representation of this data frame that can be safely
  serialized to JSON

#### [[Column Names|DataFrame#column-names]]

df.**names**() -
  return the column names of this data frame

df.**setNames**(*names*) -
  return a new data frame with column names set to *names*

df.**rename**(*nameMap*)  TODO

df.**resetNames**() -
  return a new data frame with all column names reset

#### [[Missing Values|DataFrame#missing-values]]

df.**isNa**() -
  return a boolean data frame indicating which elements are missing

df.**dropNa**() -
  return a data frame after dropping rows containing any missing values

df.**fillNa**() TODO

#### [[Subset Selection / Modification|DataFrame#subset-select-mod]]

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

df.**locAt**(*lookupCols*, *lookupKey*, *colSelect*) -
  return a single element via key lookup

df.**head**([*n*]) -
  return a data frame of the first *n* rows

df.**tail**([*n*]) -
  return a data frame of the last *n* rows

df.**ifElse**(*cond*, *other*)  TODO

#### [[Column / Row Iteration|DataFrame#column-row-iteration]]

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

df.**mapRowDfs**(*func*, [*thisArg*]) -
  return the array result of applying *func* to each row data frame

#### "Column Map" Shorthand

df.**query**(*func*)  TODO

df.**transform**(*func*)  TODO

df.**evalWith**(*func*)   TODO

#### [[Row Uniqueness|DataFrame#row-uniqueness]]

df.**unique**() -
  return a new data frame containing only unique rows

df.**nUnique**() -
  return the number of unique rows

df.**duplicated**([*keep*]) -
  return a boolean vector indicating which rows are duplicates

#### [[Grouping|DataFrame#grouping]]

df.**groupBy**()  TODO

df.**groupApply**(*colSelect*, *func*, [*colNames*]) -
  group by the selected columns and apply *func* to each group

#### [[Reshaping and Sorting|DataFrame#reshaping-and-sorting]]

df.**transpose**([*preservedColName*], [*headerSelector*]) -
  return the result of transposing rows and columns

df.**sort**(*colSelect*, [*ascending*]) -
  return the result of sorting this data frame using the selected columns

df.**melt**(*idVars*, [*varName*], [*valueName*]) -
  "unpivot" a data frame from wide format to long format

df.**pivot**(*pivotCol*, *valueCol*, [*opts*]) -
  pivot a data frame based on a "column pivot" column and a "value" column

#### [[Joins|DataFrame#joins]]

df.**join**(*other*, *how*, [*opts*]) -
  join this data frame with *other*

df.**semiJoin**() TODO

df.**antiJoin**() TODO

df.**orderedJoin**()  TODO  ?  like R data.table
