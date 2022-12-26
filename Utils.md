Miscellaneous utilities, not necessarilty related to the main theme of the efio library.
These are intended for usage in lua to achieve respective functionalities not available in pure lua.

Can be refactored in the future as a separate library along with many such utility functions


## Single precistionfloatint point and double precision floating point related functions

### float max_float()
DESCRIPTION: returns the maximum value of a float

### double max_double()
DESCRIPTION: returns the maximum value of a double

### long double max_long_double()
DESCRIPTION: returns the maximum value of a long double

### int isfloat_nan(float f)
DESCRIPTION: returns 1 if the input float is not a number
INPUT:
	float f

### int isfloat_inf(float f)
DESCRIPTION: returns 1 if the input float is infinity
INPUT:
	float f

### int isdouble_nan(double d)
DESCRIPTION: returns 1 if the input double is not a number
INPUT:
	double d

### int isdouble_inf(double d)
DESCRIPTION: returns 1 if the input double is infinity
INPUT:
	double d




