### Cells

Cells, frequently referred to as *objects* in the Poly/ML code, are areas of the heap.  A cell can range in size from zero to a maximum which depends on the word size.  Every cell has a *length word* at the beginning and except for a few special cases all addresses in Poly/ML point to the first data word of the cell so the length word is always at the address minus one.  

In the run-time system the address of a cell is represented by a pointer to the [PolyObject](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/globals.h#L301) class. 

Note that the address of a cell always points at the first data word of the cell. Zero-sized cells have no data cells and so consist only of a length word.  If a zero-sized cell happens to occupy the last word in a page the address of the cell will actually be the first word of the following page.  This requires care when testing to see if a [cell is in a particular region](https://github.com/polyml/polyml/blob/cebe545d2304d583f107d391fab41c270bd88d07/libpolyml/memmgr.h#L329).

#### The length word during ML execution

When ML code is executing the data in the length word always follows a standard format.   During certain run-time operations, such as garbage-collection, the length word can be used for other purposes, as detailed below, but the format will be restored in any cells that are visible to the ML code before ML execution is resumed.

The length word contains the number of data words in the low order 3 bytes on 32-bit platforms and the [compact 32 bit](Internals/Compact32Bit.md) version or the low order 7 bytes on 64-bit platforms. This determines the maximum size of a cell. The high order byte contains flag bits which indicate the kind of value that the cell contains.

ML code can extract the length of a cell using [`RunCall.memoryCellLength`](../Basis/Runcall.md) and the flags byte using `RunCall.memoryCellFlags`.

###### Flags byte

The flags byte in the length word contains information about the data in the cell.

Perhaps the most important bit is the *mutable* bit (0x40).  This is set in cells that contain [mutable](Internals/MutableData.md) data.  To some extent the remaining bits are interpreted differently depending on whether or not this bit is set.

The two lower order bits are used together to indicate the type of data held in the cell.

Zero (00) in these bits indicates *word* data.  Each word of such a cell is a valid ML [value](Internals/Value.md) i.e. a tagged integer or an address.  Immutable word data cells are usually by far the most common since they are used for list cells and tuples.  Mutable word data cells are used for refs and arrays.

One (01) indicates that the cell contains *byte* data.  The contents of such a cell is ignored by the garbage-collector.  Immutable byte data cells are used for strings and also for long-format arbitrary precision values.  Mutable byte data is used for Word8Array.array values and also for volatile values in the foreign function interface.

Two (10) is used for code cells.  These were previously held in the heap alongside other data but these cells are now treated specially and kept in a separate code area.

Three (11) is used for closures in [Compact 32 bit](Internals/Compact32Bit.md) mode.  The first word of a closure is the address of the code of a function.  In native code mode a code address is the same size as any other address and closures are simply word cells.  However in compact 32 bit mode a code address is 64-bits while other values are 32-bits so closure cells have to be marked specially. Closures are usually immutable however the code to create mutually-recursive functions can sometimes create a closure that is initially mutable.  The cell is then made immutable by clearing the mutable bit when the declaration is complete.

The *no-overwrite* bit (0x08) is only used in mutable cells.  It indicates that the save-state operation should treat the cell specially.  Normally when a saved state is loaded the mutable values in the parent are overwritten by values in the child.  This bit indicates that this should not happen for these cells.  It is used for mutable values associated with input-output streams and also for mutexes and condition variables.  This ensures that loading a saved state does not modify TextIO.stdIn or TextIO.stdout or lock or unlock a mutex.

The *negative* or *profile* bit (0x10) is interpreted differently for byte data and word data.  For byte data it is used as a sign bit for long-format arbitrary precision values and is set on negative values.  For word data and closures it indicates that the cell contains the address of the allocating function and is used when profiling allocations.

The *weak* bit is set only on mutable cells, although see below for how it is used temporarily on immutable data.  The interpretation is different according to whether the cell is used for byte data or word data.  When this bit is set on a word data mutable cell the cell will have been created by `Weak.weak` or `Weak.weakArray.` Such a cell can be changed by the garbage collector to indicate that the related value is no longer reachable.  For byte data this is used for external references and volatile values.  A volatile value contains the address of C-language data which is only valid in the current session.  The contents are always cleared to zero when the cell is loaded from an executable or a saved state.

#### Special use of the length word

During garbage-collection and similar operations in the run-time system the length word may be used to hold other data.

The high-order bit in the length word is the *tombstone bit*. If this bit is set it indicates that the cell has been moved to a new address.  The address is encoded in the remaining bits of the length word.  See [OBJ_IS_POINTER](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/globals.h#L289) and the subsequent macros.  These are generally used through the [PolyObject](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/globals.h#L301) class. 

The *mark bit* (0x04) is used during the mark phase of a major garbage collection.  It is set when a cell is visited during a scan of the heap and indicates that the cell is live.  It also indicates that any addresses in the cell have been scanned or will be scanned.  All the remaining bits retain their usual meaning.

The length word is used specially in `PolyML.shareCommonData`.  The weak bit is used to indicate that a cell has been added to the sharing chain and that the low order 3 or 7 bytes contain the *depth* rather than  the length.  Before the function returns all length words are restored to their usual meaning.
