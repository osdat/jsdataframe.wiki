
# Number Vector

## <a name="operators"></a>Operators

numVec.**add**(*other*)
* Returns a number vector resulting from element-wise addition of this
vector and *other*
* *other* - can be a number vector, an array of numbers, or a single number

numVec.**sub**(*other*)
* Returns a number vector resulting from element-wise subtraction of this
vector by *other*
* *other* - can be a number vector, an array of numbers, or a single number

numVec.**mul**(*other*)
* Returns a number vector resulting from element-wise multiplication of this
vector and *other*
* *other* - can be a number vector, an array of numbers, or a single number

numVec.**div**(*other*)
* Returns a number vector resulting from element-wise division of this
vector by *other*
* *other* - can be a number vector, an array of numbers, or a single number

numVec.**mod**(*other*)
* Returns a number vector resulting from element-wise modulo (remainder)
using the `%` JavaScript operator
* *other* - can be a number vector, an array of numbers, or a single number

numVec.**pow**(*other*)
* Returns a number vector resulting from element-wise application of
[Math.pow](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/pow)
using this vector as the base and *other* as the exponent
* *other* - can be a number vector, an array of numbers, or a single number

## <a name="unary-functions"></a>Unary Functions

numVec.**abs**()
* Returns the result of element-wise application of
[Math.abs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs) (absolute value)

numVec.**sqrt**()
* Returns the result of element-wise application of
[Math.sqrt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/sqrt) (square root)

numVec.**sign**()
* Returns the result of element-wise application of
[Math.sign](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/sign)

numVec.**ceil**()
* Returns the result of element-wise application of
[Math.ceil](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/ceil) (integer ceiling)

numVec.**floor**()
* Returns the result of element-wise application of
[Math.floor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/floor) (integer floor)

numVec.**round**() -
* Returns the result of element-wise application of
[Math.round](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/round)

numVec.**exp**() -
* Returns the result of element-wise application of
[Math.exp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/exp) (exponentiation with Math.E as the base)

numVec.**log**() -
* Returns the result of element-wise application of
[Math.log](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/log) (natural log)

numVec.**sin**() -
* Returns the result of element-wise application of
[Math.sin](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/sin) (sine using radians)

numVec.**cos**() -
* Returns the result of element-wise application of
[Math.cos](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/cos) (cosine using radians)

numVec.**tan**() -
* Returns the result of element-wise application of
[Math.tan](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/tan) (tangent using radians)

numVec.**asin**() -
* Returns the result of element-wise application of
[Math.asin](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/asin) (arcsine in radians)

numVec.**acos**() -
* Returns the result of element-wise application of
[Math.acos](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/acos) (arccosine in radians)

numVec.**atan**() -
* Returns the result of element-wise application of
[Math.atan](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/atan) (arctangent in radians)

numVec.**diff**() TODO

numVec.**lag**()  TODO

numVec.**cut**()  TODO

numVec.**qcut**() TODO

## <a name="aggregation"></a>Aggregation

numVec.**sum**([*skipNa*])
* Return the sum of the elements
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.
* The result of attempting to sum 0 (non-ignored) elements will be 0

numVec.**cuSum**([*skipNa*])
* Returns a vector containing the cumulative sums
* *skipNa* - a boolean with true (the default) causing missing values to
result in a missing output only where they occur, leaving the running sum
intact for subsequent elements.  If false, any missing element will cause
all subsequent elements to be missing.

numVec.**mean**([*skipNa*])
* Returns the mean of the elements
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.
* If there aren't any non-ignored elements in the vector, the result will
be NaN

numVec.**stdev**([*skipNa*])
* Returns the
[corrected sample standard deviation](https://en.wikipedia.org/wiki/Standard_deviation#Corrected_sample_standard_deviation)
of the elements.  This is just the square root of the unbiased sample variance.
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.
* If the number of non-ignored elements in the vector is 0 or 1, the result
will be NaN

numVec.**var**([*skipNa*])
* Returns the unbiased sample variance of the elements
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.
* If the number of non-ignored elements in the vector is 0 or 1, the result
will be NaN

numVec.**describe**() TODO

numVec.**median**() TODO

numVec.**quantile**() TODO
