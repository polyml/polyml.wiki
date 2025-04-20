****Poly/ML Values****

Fundamentally all values in Poly/ML are single words.  A word may be either a native word i.e. a 32-bit quantity on 32-bit platforms or a 64-bit word on a 64-bit platform but in the compact 32-bit version it is a 32-bit word even on a 64-bit platform. 

Computations may operate on values that are the addresses of cells or values that are numerical.  Polymorphic functions or datatypes could deal with either sort of value.  To allow the garbage collector to distinguish them Poly/ML uses a tag bit which is always the least significant bit in a value.  If that bit is set the value is a numerical; if it is unset the value is an address of some form.

The tag bit is not just used by the garbage collector.  For some types it is also used to distinguish values. Arbitrary precision integers are represented by tagged numerical values if the value is short enough, otherwise by the address of a byte segment.  Datatypes of certain forms are compiled such that the constructed values can be distinguished using the tag bit.  A particular example is the `list` datatype.

In the run-time system a Poly/ML word is generally represented using the [PolyWord](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/globals.h#L136) class in [libpolyml/globals.h](https://github.com/polyml/polyml/blob/master/libpolyml/globals.h).  Numerical (tagged) values are generally represented by [POLYSIGNED](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/globals.h#L76) or [POLYUNSIGNED](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/globals.h#L77) which are signed and unsigned ints of the appropriate length.
