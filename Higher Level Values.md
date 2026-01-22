# Higher Level Values

This section describes how higher-level values are implemented using the [[low-level values|Value]]. 

### Integers

Poly/ML supports two forms of integer.  Values of type `FixedInt.int` are implemented as tagged values.  The representation uses the upper 31 or 63 bits and treats it as a signed value.  Operations on values of this type will raise the `Overflow` exception if the result overflows.

Poly/ML also supports arbitrary precision arithmetic.  Values of type `LargeInt.int` are arbitrary precision values.  `IntInf.int` is the same type.  There are two different representations of values of this type.  If the value is within the range that can be represented by a tagged integer that representation is always used.  Otherwise the value is represented as the address of a cell containing byte data.  Values in this format are stored as sign and magnitude with the sign bit held in the length word.  The precise representation of the byte data depends on the arbitrary precision package used.  The GMP package uses an array of *limbs* which are typically machine words.  The Poly/ML run-time system also supports a simple implementation in terms of bytes that can be used if GMP is not available.

By default the basic `int` type is `FixedInt.int` but it can be changed to `LargeInt.int` by providing the option `--enable-intinf-as-int` to `configure`.  

### Words

There are a number of different word types with different numbers of bits.  Words are unsigned values and operations wrap around rather than raising the Overflow exception.  The basic form is `Word.word` which is a tagged value.  This type is 63 bits on a native 64-bit platform and 31 bits on native 32-bit or compact 32-bit architectures. 

`LargeWord.word` is the same as `SysWord.word`.  It is 64-bits on all 64-bit platforms including compact 32-bits and 32-bits on native 32-bit platforms. Values of this type are represented as the addresses of cells containing the value as byte data.

`Word8.word` values are implemented in terms of basic Word.word values so are always tagged values.

`Word32.word` values are implemented differently depending on whether the values will fit into a tagged value.  On native 64-bit platforms they are implemented in terms of `Word.word` and are tagged values.  On other platforms they are implemented in terms of `LargeWord.word` and are the addresses of byte cells.

### Strings

Strings are implemented as cells containing byte data. The first word of the cell is treated specially and is always the length of the string as a number of bytes.  This is necessary because the length word used by the garbage collector only gives the number of full words used by the cell rather than the number of bytes.  In ML all 256 character values are valid so the use of the null character to terminate strings, as in the C language, is not possible.

Characters, the `char` type, are implemented as tagged values.

`CharVector.vector` is another interface to strings that uses the same implementation.

### Floating point

Poly/ML supports two floating point values.  Values of type `Real.real` are IEEE 64-bit double precision values.  They are always implemented as cells of byte data.

Values of type `Real32.real` are 32-bit single-precision values.  The implementation differs depending on the platform.  On native 64-bit platforms they are implemented as tagged values.  The value itself is held in the high-order 32-bits.  On other platforms they are stored as cells of byte data in a similar way to values of type `Real.real`.

### Tuples and Records

Tuples and records are implemented as cells of multiple words, except in the special case of records with a single field which are implemented as the value of the field alone.  The empty record, `{}`, represents the value of type `unit` and is represented by a tagged zero. 

The order of the fields in memory follows the sequence of the fields in a tuple.  In a record the fields are in alphabetical order except that shorter names always precede longer ones.  The reason for this is that ML defines that records and tuples are interchangeable and that the fields of a tuple can be accessed either by a tuple pattern or by a record selector.  The fields `#0` to `#9` must be before `#10`.

### Vectors and Arrays

Polymorphic vectors and arrays are generally implemented as cells of multiple words.  The length word of the cell is used for the length of the vector or array.

There are some special implementations of monotype vectors and arrays.

 `Word8Vector.vector` values are implemented as strings.  This simplifies the conversion operations in the `Byte` structure which typically just require a type cast.  It also means that run-time IO operations that handle `Word8Vector.vector` values can use the string operations in the run-time system.

`Word8Array.array` values are implemented using cells containing the byte data along with a separate length value.

`BoolVector.vector` and `BoolArray.array` are implemented as bit vectors and arrays with the data in byte cells.
