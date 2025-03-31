# Trap

Traps are a way in which the ML code may call into the run-time system.  They are distinct from the normal run-time system calls and are only produced by the code-generator.  They are used for relatively uncommon cases.

Currently the code-generators generate traps in three different cases:

1. To handle the case of allocating memory on the heap when the thread's heap space is exhausted.

2. When the stack space available for a thread is about to be exceeded.

3. During the boot-strap process when machine code needs to call interpreted code.



Both the X86 and ARM code-generators have two different variants of the stack space trap depending on the amount of space required by the function.




