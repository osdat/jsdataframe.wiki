# Boolean Vector

Boolean operators for missing values (nulls) follow the same convention as R
in that if either operand is missing the result will be missing if and
only if the outcome is ambiguous.  For example, "false or null" evaluates
to null but "true or null" evaluates to true.

boolVec.**and**(*other*)
* Returns a boolean vector resulting from element-wise boolean "and"
between this vector and *other* according to the truth table below
* *other* - can be a boolean vector, an array of booleans, or a single boolean

| p | q | p.and(q) |
| --- | --- | --- |
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |
| true | null | null |
| false | null | false |
| null | true | null |
| null | false | false |
| null | null | null |

boolVec.**or**(*other*)
* Returns a boolean vector resulting from element-wise boolean "or"
between this vector and *other* according to the truth table below
* *other* - can be a boolean vector, an array of booleans, or a single boolean

| p | q | p.or(q) |
| --- | --- | --- |
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |
| true | null | true |
| false | null | null |
| null | true | true |
| null | false | null |
| null | null | null |

boolVec.**not**()
* Returns the element-wise boolean negation of this vector according to
the truth table below

| p | p.not() |
| --- | --- |
| true | false |
| false | true |
| null | null |

boolVec.**xor**(*other*)
* Returns a boolean vector resulting from element-wise boolean "exclusive or"
between this vector and *other* according to the truth table below
* *other* - can be a boolean vector, an array of booleans, or a single boolean

| p | q | p.xor(q) |
| --- | --- | --- |
| true | true | false |
| true | false | true |
| false | true | true |
| false | false | false |
| true | null | null |
| false | null | null |
| null | true | null |
| null | false | null |
| null | null | null |

boolVec.**all**([*skipNa*])
* Returns true if all elements are true; equivalent to reducing all elements
via boolean "and"
* *skipNa* - a boolean (default false) causing all missing values to be
ignored if true
* If there aren't any non-ignored elements in the vector,
the result will be true

boolVec.**any**([*skipNa*])
* Returns true if any element is true; equivalent to reducing all elements
via boolean "or"
* *skipNa* - a boolean (default false) causing all missing values to be
ignored if true
* If there aren't any non-ignored elements in the vector,
the result will be false

boolVec.**sum**([*skipNa*])
* Returns the number of true elements
* *skipNa* - a boolean (default true) causing missing values to be
ignored if true.  If false, any missing element will cause the result
to be NaN.

boolVec.**which**()
* Returns the integer indices of the true elements only.  Missing values are
treated as false.
