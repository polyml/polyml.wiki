# Trap

Traps are a way in which the ML code may call into the run-time system and are only used in very special circumstances.

The normal entry from ML to the run-time system is by way of the `PolyXYZ` function entries.  These use C calling conventions.  The [[RunCall.rtsXYZ|../Basis/RunCall]] functions create interface functions that allow ML code to call with the C conventions.  This requires the arguments to be in specific registers and typically do not preserve register values across the call.

This calling mechanism is not always suitable and instead a different mechanism, a *trap,* is used.

Currently the code-generators generate traps in three different cases:

1. To handle the case of allocating memory on the heap when the thread's heap space is exhausted.

2. When the stack space available for a thread is about to be exceeded.

3. During the boot-strap process when machine code needs to call interpreted code.

Both the X86 and ARM code-generators have two different variants of the stack space trap depending on the amount of space required by the function.

Traps are not used in the interpreted version.  The cases where traps are used in the X86 and ARM code-generators are instead handled by the interpreter itself.

Allocating memory is very common but in nearly all cases there will be sufficient space.  Similarly, when entering a function the usual case is that there is sufficient stack space available.  For efficiency the code produced by the code-generator is biassed towards these common cases and the unusual case, when an entry to the run-time system is required, can be made more expensive.  Nevertheless the code appears very frequently even if it is not usually executed.

The trap call is usually one or two instructions that cause a jump to an address in the assembly code section.  This preserves all the registers before in turn calling into the machine-dependent C++ section.  Returning from a trap involves the reverse process of calling the assembly code to reload the registers and return to ML.

A trap may well result in a garbage-collection and that will require the collector to scan and possibly change any addresses that the code was using.  That includes values in the saved registers.  The code-generator stores a *register mask* in the code immediately after the trap.  Registers in the mask are those that may contain addresses or, if they do not, contain tagged values.  Note that other registers may contain arbitrary bit-patterns but still need to be restored.  An example of this is when computing a result of type `LargeWord.word`.  The code first computes the result into a register and then allocates a cell marked as holding byte data before storing the register value into the cell.  If a trap occurs during the allocation the register contents must be restored but because a `LargeWord.word` value uses all the available bits it is not a tagged integer.

The process of returning from a trap skips over the register mask.
