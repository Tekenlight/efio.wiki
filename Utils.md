Miscellaneous utilities, not necessarilty related to the main theme of the efio library.
These are intended for usage in lua to achieve respective functionalities not available in pure lua.

Can be refactored in the future as a separate library along with many such utility functions


## Single precistion floatint point and double precision floating point related functions

### float max\_float()
    DESCRIPTION: returns the maximum value of a float

### double max\_double()
    DESCRIPTION: returns the maximum value of a double

### long double max\_long\_double()
    DESCRIPTION: returns the maximum value of a long double

### int isfloat\_nan(float f)
    DESCRIPTION: returns 1 if the input float is not a number
    ARGUMENTS:
        float f

### int isfloat\_inf(float f)
    DESCRIPTION: returns 1 if the input float is infinity
    ARGUMENTS:
        float f

### int isdouble\_nan(double d)
    DESCRIPTION: returns 1 if the input double is not a number
    ARGUMENTS:
        double d

### int isdouble\_inf(double d)
    DESCRIPTION: returns 1 if the input double is infinity
    ARGUMENTS:
        double d


## Encoding and decoding functions

### unsigned char \*hex\_encode(const unsigned char \*data, size\_t input\_length, size\_t \*output_\length)
    DESCRIPTION:
        Encodes the given input binary data to HEX string format.
        Memory needed for the returned string is allocated within and the calling functions is
        expected to free the memory.
    PARAMETERS:
        const unsigned char \*data : binary data
        size\_t input\_length       : size of the binary data
        size\_t \*output\_length     : pointer to variable of type size\_t where the length of the output
                                    buffer will be written
    RETURN:
        output\_length
        unsigned char \*           : output buffer

### unsigned char \*hex\_decode(const unsigned char \*data, size\_t input\_length, size\_t \*output\_length)
    DESCRIPTION:
        Decodes the input hex string
        Memory needed for the returned binary data is allocated within and the calling functions is
        expected to free the memory.
    PARAMETERS:
        const unsigned char \*data : string data
        size\_t input\_length       : size of the string data
        size\_t \*output\_length     : pointer to variable of type size\_t where the length of the output
                                    buffer will be written
    RETURN:
        output\_length
        unsigned char \*           : output buffer

### unsigned char \*base64\_encode(const unsigned char \*data, size\_t input\_length, size\_t \*output\_length)
    DESCRIPTION:
        Encodes the given input binary data to base64 string format.
        Memory needed for the returned string is allocated within and the calling functions are
        expected to free the memory.
    PARAMETERS:
        const unsigned char \*data : binary data
        size\_t input\_length       : size of the binary data
        size\_t \*output\_length     : pointer to variable of type size\_t where the length of the output
                                    buffer will be written
    RETURN:
        output\_length
        unsigned char \*           : output buffer

### unsigned char \*base64\_decode(const unsigned char \*data, size\_t input\_length, size\_t \*output\_length)
    DESCRIPTION:
        Decodes the input base64 encoded string
        Memory needed for the returned binary data is allocated within and the calling functions are
        expected to free the memory.
    PARAMETERS:
        const unsigned char \*data : string data
        size\_t input\_length       : size of the string data
        size\_t \*output\_length     : pointer to variable of type size\_t where the length of the output
                                    buffer will be written
    RETURN:
        output\_length
        unsigned char \*           : output buffer



## \#include \<ev\_compression.h\>

### int compress\_inp\_buf(void \*in, size\_t in\_size, void \*\*out\_ptr, size\_t\* out\_len)
    DESCRIPTION:
        Compresses the input buffer of given size using zlib, and at Z\_DEFAULT\_COMPRESSION level
        Memory needed for the returned binary data is allocated within and the calling functions are
        expected to free the memory.
    PARAMETERS:
        void \* data          : input buffer, data to be compressed
        size\_t in\_size      : size of the input data
        void \*\* out\_ptr    : pointer to to be allocated pointer where the compressed data will be written
        size\_t \* out\_len   : pointer to variable of type size\_t where the length of the output
                                buffer will be written
    RETURN:
        int ret               : Z\_OK (0) in case of successful compression, error value otherwise

### int uncompress\_inp\_buf(void \*in, size\_t in\_size, void \*\*out\_ptr, size\_t\* out\_len)
    DESCRIPTION:
        Decompresses the input buffer of given size using zlib. 
        Memory needed for the returned binary data is allocated within and the calling functions are
        expected to free the memory.
    PARAMETERS:
        void \* data          : input compressed data
        size\_t in\_size      : size of the input data
        void \*\* out\_ptr    : pointer to to be allocated pointer where the decompressed data will be written
        size\_t \* out\_len   : pointer to variable of type size\_t where the length of the output
                                buffer will be written
    RETURN:
        int ret               : Z\_OK (0) in case of successful compression, error value otherwise


### const char \* zerr(int ret)
    DESCRIPTION:
        Returns the string discription of the given error
    PARAMETERS:
        int ret               : integer value returned by either of compress or uncompress functions above

    RETURN:
        const char \*         : Descripton of the error message


