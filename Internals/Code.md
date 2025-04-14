### Code

The Poly/ML compiler generates machine code for the target architecture.  Unlike other compilers the code is generated and held in memory rather than being written out to disc.  Generally each function is compiled into a separate piece of code.  In earlier versions of Poly/ML the code segments were cells in the general heap.  This is no longer the case and machine code is now held in a separate area of memory but the format of segments of code still resemble heap cells.

ML allows functions to be redefined and this can result in the code of a previous definition to no longer be relevant.  The code area is garbage-collected but this only occurs during a major garbage-collection.

Compiling a function requires the code segment to be written but running the function requires it to be executable.  Recently operating systems such as SELinux, NetBSD and MacOS have placed restrictions to prevent memory from being simultaneously writable and executable and this has complicated the creation of code.
