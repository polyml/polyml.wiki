****Cells****

Cells, frequently referred to as *objects* in the Poly/ML code, are areas of the heap.  A cell can range in size from zero to a maximum which depends on the word size.  Every cell has a *length word* at the beginning and except for a few special cases all addresses in Poly/ML point to the first data word of the cell so the length word is always at the address minus one.  

The length word usually contains the number of data words in the low order 3 bytes on 32-bit platforms and the [compact 32 bit](Compact32Bit.md) version or the low order 7 bytes on 64-bit platforms.  This determines the maximum size of a cell.  The high order byte usually contains flag bits which indicate the kind of value that the cell contains.

In the run-time system the address of a cell is represented by a pointer to the [PolyObject](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/globals.h#L301) class. 

Note that the address of a cell always points at the first data word of the cell. Zero-sized cells have no data cells and so consist only of a length word.  If a zero-sized cell happens to occupy the last word in a page the address of the cell will actually be the first word of the following page.  This requires care when testing to see if a [cell is in a particular region](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/memmgr.h#L329).


