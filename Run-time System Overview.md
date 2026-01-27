### Run-time System Overview

Most of the Poly/ML system is written in Standard ML but there are some parts which are needed to support ML and need to be written in another language.  This forms the run-time system and is written mostly in C++ with small parts in assembly language.

The run-time system is needed for two purposes.  One case is for storage management such as garbage-collection.  The other case is to provide an interface to the operating system such as file access.

The run-time system is put together as a sharable library in the libpolyml directory.  There is one exception, [polystub.c](https://github.com/polyml/polyml/blob/master/libpolymain/polystub.c), which is found in libpolymain.

##### General definitions and support

[globals.h](https://github.com/polyml/polyml/blob/master/libpolyml/globals.h) contains definitions of the fundamental types used in the run-time system particularly the PolyWord and PolyObject classes.

[rtsentry.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/rtsentry.cpp) and [rtsentry.h](https://github.com/polyml/polyml/blob/master/libpolyml/rtsentry.h)  contain functions to support run-time system calls from ML, in particular a global table that allows the address of an entry point to the run-time system call to be found from its name.  Each run-time function call is declared as external and when an object file containing ML code is linked with the run-time system as a library the linker will make the connections.  However when an external reference is first created or if a reference is read in, such as from a saved state, the external references have to be found explicitly.  In Windows external references are defined as `__declspec(dllexport)`.  This can cause problems with the code browser in Visual C++ and the entry in  [cpp.hint](https://github.com/polyml/polyml/blob/master/libpolyml/cpp.hint) is intended to avoid this.

Some sections of the run-time system need to maintain pointers to ML data structures and these must be treated as roots for the garbage collector. [rts_module.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/rts_module.cpp) and [rts_module.h](https://github.com/polyml/polyml/blob/master/libpolyml/rts_module.h) define the RtsModule class and associated functions that support that. 

[run_time.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/run_time.cpp) and [run_time.h](https://github.com/polyml/polyml/blob/master/libpolyml/run_time.h) provide support functions for the rest of the run-time system, in particular for raising ML exceptions.  When an ML exception is raised a C++ exception is thrown. [noreturn.h](https://github.com/polyml/polyml/blob/master/libpolyml/noreturn.h) defines the `NORETURNFN` macro that indicates that a function raises a C++ exception rather than returning normally.

save_vec.cpp
save_vec.h
scanaddrs.cpp
scanaddrs.h
[sys.h](https://github.com/polyml/polyml/blob/master/libpolyml/sys.h) contains exception identifiers for exceptions that can be raised within the run-time system.  In older versions of the Poly/ML system this contained a much wider range of definitions.
diagnostics.cpp
diagnostics.h

[polystring.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/polystring.cpp) and [polystring.h](https://github.com/polyml/polyml/blob/master/libpolyml/polystring.h) contain functions to convert between the Poly/ML strings and C strings. There are also functions to support Unicode strings on Windows.

version.h

##### Initialisation

polystub.c
mpoly.cpp
mpoly.h
winguiconsole.cpp
winguiconsole.h
winstartup.cpp
winstartup.h
PolyControl.h

##### Memory Management

The main part of the memory management is handled by [memmgr.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/memmgr.cpp) and [memmgr.h](https://github.com/polyml/polyml/blob/master/libpolyml/memmgr.h.) There is a single object [`gMem`](https://github.com/polyml/polyml/blob/1aba63b4ecab3b888bec7d8a5318008ea9951d6d/libpolyml/memmgr.h#L489) that contains tables with pointers to the various memory segments that make up the heap. 

Low-level memory allocation is handled by [osmem.h](https://github.com/polyml/polyml/blob/master/libpolyml/osmem.h) which defines an interface.  There are two different implementations, [osmemwin.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/osmemwin.cpp), for Windows and [osmemunix.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/osmemunix.cpp) for Linux, Mac/OS, BSD and similar. 

Generally the memory management system requests pages from the operating system and allows the operating system to determine placement.  However there are some complications.  The [[compact 32 bit|Compact32Bit]] system requires the heap to lie within a region that can be indexed by a 32-bit number.  On this platform the low-level allocator reserves a contiguous space at the start and then creates pages at specific addresses within it.

Allocating space for machine code also has complications.  Some operating systems forbid programs from having pages that are simultaneously executable and writable.  Compiling code requires pages to be writable in order to store instructions yet those instructions must then be executable.  On Mac/OS it is possible to mark pages with the `MAP_JIT` flag and then to switch the status between writable and executable.  On NetBSD and SELinux the same area is mapped at two separate addresses.

The overall size of the heap is controlled by [heapsizing.h](https://github.com/polyml/polyml/blob/master/libpolyml/heapsizing.h) and [heapsizing.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/heapsizing.cpp).  The heap sizing code adjusts the size of the heap to control the time spent in the garbage collector.

##### Garbage collection

The garbage collector manages the heap by periodically clearing out cells that are no longer reachable.  The remaining cells are compacted are their addresses updated.  Although the garbage collector itself is multi-threaded it requires all the threads running ML or other parts of the run-time system to first be suspended.

The overall top-level of the garbage collector is in [gc.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gc.cpp) and [gc.h](https://github.com/polyml/polyml/blob/master/libpolyml/gc.h).

[quick_gc.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/quick_gc.cpp) is the minor garbage collector.  This is run whenever the heap is full and copies reachable cells from allocation areas into longer-term areas.  Mutable and immutable cells are copied to separate areas.  Mutable cells in these areas are scanned during subsequent minor collections but space in these areas is not recovered by subsequent minor collections.

Over time more and more space is used by these target areas and a full garbage collection is required.  This is a *mark-sweep* collector and runs as several phases.

The first phase involves marking all reachable data and the code for this is found in [gc_mark_phase.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gc_mark_phase.cpp).  This phase first sets the mark bit in the length word of reachable cells and then converts this into a bit map using code in [bitmap.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/bitmap.cpp) and [bitmap.h](https://github.com/polyml/polyml/blob/master/libpolyml/bitmap.h). 

After this there is a phase that checks for *weak* references, [gc_check_weak_ref.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gc_check_weak_ref.cpp). 

The next phase involves compacting the memory by copying live cells into memory that was occupied by unreachable cells: [gc_copy_phase.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gc_copy_phase.cpp).  Finally the addresses of cells that have been moved are updated to point to their new locations: [gc_update_phase.cpp.](https://github.com/polyml/polyml/blob/master/libpolyml/gc_update_phase.cpp)

If memory is extremely short the garbage collector runs a *sharing pass*,  [gc_share_phase.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gc_share_phase.cpp), before the mark phase.  This attempts to recover space by merging cells that contain the same data, in a similar way to `PolyML.shareCommonData`.   This is very expensive and avoided if possible.

There are several support modules for the garbage collector.  Each phase of the collector is multi-threaded although phases do not overlap.  Support for this is in [gctaskfarm.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gctaskfarm.cpp) and [gctaskfarm.h](https://github.com/polyml/polyml/blob/master/libpolyml/gctaskfarm.h).   Information about the progress of the collection is made available to other processes through code in [gc_progress.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/gc_progress.cpp) and [gc_progress.h](https://github.com/polyml/polyml/blob/master/libpolyml/gc_progress.h).  Because all ML threads are suspended during garbage collection this information is not available to the current process.  

Debugging the garbage collector is often difficult because problems can occur at some point after the garbage collection has completed and when normal ML execution has resumed.  It is possible to enable extra checking, in [check_objects.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/check_objects.cpp) and [check_objects.h](https://github.com/polyml/polyml/blob/master/libpolyml/check_objects.h) by means of command line options.

##### Architecture-specific

The run-time system is written in C++ and largely independent of the architecture.  However some of the code has to provide an interface between ML and the rest of the run-time system and this requires some code that is specific to the architecture.

The interface to this is defined in [machine_dep.h](https://github.com/polyml/polyml/blob/master/libpolyml/machine_dep.h).  This interface is implemented by code for the X86 ([x86_dep.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/x86_dep.cpp)), the ARM64 ([arm64.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/arm64.cpp)) and for the byte-code interpreted version ([interpreter.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/interpreter.cpp)).

For the ARM64 there is also a small piece of assembly code in [arm64assembly.S](https://github.com/polyml/polyml/blob/master/libpolyml/arm64assembly.S).

For the X86 the assembly code is implemented in separate files for the 32-bit and 64-bit machines.  A further division is needed because the syntax of assembly code is different on Windows and Unix-like systems.  On Windows the MASM assembler used whereas on Unix it is usually GAS.  These files are  [x86assembly_gas32.S](https://github.com/polyml/polyml/blob/master/libpolyml/x86assembly_gas32.S), [x86assembly_gas64.S](https://github.com/polyml/polyml/blob/master/libpolyml/x86assembly_gas64.S), [x86assembly_masm32.S](https://github.com/polyml/polyml/blob/master/libpolyml/x86assembly_masm32.S) and [x86assembly_masm64.S](https://github.com/polyml/polyml/blob/master/libpolyml/x86assembly_masm64.S).

The byte-code interpreter itself is found in [bytecode.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/bytecode.cpp) and [bytecode.h](https://github.com/polyml/polyml/blob/master/libpolyml/bytecode.h) with symbolic definitions of the opcodes themselves in  [int_opcodes.h](https://github.com/polyml/polyml/blob/master/libpolyml/int_opcodes.h).   The byte code interpreter is actually included in the X86 and ARM64 versions of the run-time system since it is needed during the bootstrap process.

##### Concurrency

Concurrency is mainly dealt with by [processes.cpp](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/processes.cpp) and [processes.h](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/processes.h). On Unix-like systems this is through the `pthreads `library whereas on Windows system library calls are used.  

[locking.cpp](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/locking.cpp) and [locking.h](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/locking.h) contain definitions of mutexes and condition variables that are used internally in the rest of the run-time system.  They were originally written before the wide-spread availability of suitable standard C++ libraries for concurrency and it may well be worth replacing the code with these.

##### Arithmetic

[arb.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/arb.cpp) and [arb.h](https://github.com/polyml/polyml/blob/master/libpolyml/arb.h) handle arbitrary precision arithmetic.  As well as being used for long-format values for ML code there are functions that are used elsewhere in the run-time system for arbitrary precision values, such as for time values.

[reals.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/reals.cpp) and [reals.h](https://github.com/polyml/polyml/blob/master/libpolyml/reals.h) contain functions for floating point arithmetic.

##### Input-output and Networking

Input-output and file-handling are fundamentally different in Windows and Unix-like systems and there are separate implementations of the run-time support.  These hide the differences enabling the ML code to work in largely the same way on both platforms. There is a common header [basicio.h](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/basicio.h) but the implementation for Posix is found in [basicio.cpp](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/basicio.cpp) while support for Windows is in [winbasicio.cpp](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/winbasicio.cpp).  There are some definitions in [io_internal.h](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/io_internal.h) that are used in the input-output system and also other parts of the run-time system.

On Windows the functions that operate on file-names use the wide-character versions of the system calls to allow non-ASCII file names to be used.

One aspect of the implementation of the I/O system is that it is still implemented using a dispatch function.  This is a relic of a restriction that used to apply to run-time system calls.  Instead of having separate run-time system calls to handle different cases there is a single dispatch function, `PolyBasicIOGeneral` which takes an integer argument that specifies the particular operation.  The use of dispatch functions no longer applies this code may be rewritten in the future as has been done in other modules.

Support for network communications is very similar in Windows and Unix and the implementation is in [network.cpp](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/network.cpp) and [network.h](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/network.h). Support for IPV6 has been added as an extension.

##### Basis Library Support

process_env.cpp
process_env.h
timing.cpp
timing.h
[errors.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/errors.cpp) and [errors.h](https://github.com/polyml/polyml/blob/master/libpolyml/errors.h) contain tables of system error codes and their string names.  These are used internally within the run-time system for some error messages and also  for the `OS` basis library structure.

A few structures in the basis library apply only to certain operating systems.  The [os_specific.h](https://github.com/polyml/polyml/blob/master/libpolyml/os_specific.h) header is used together with [unix_specific.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/unix_specific.cpp) on Unix systems and [windows_specific.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/windows_specific.cpp) on Windows.

##### Object file Creation and State Saving

exporter.cpp
exporter.h
elfexport.cpp
elfexport.h
machoexport.cpp
machoexport.h
pecoffexport.cpp
pecoffexport.h
pexport.cpp
pexport.h
savestate.cpp
savestate.h

modules.h

modules.cpp

##### X-windows

An interface to the X-Windows and Motif libraries were written many years ago and are no longer actively maintained.  The interface is in  [xwindows.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/xwindows.cpp) and  [xwindows.h](https://github.com/polyml/polyml/blob/master/libpolyml/xwindows.h)   [xcall_numbers.h](https://github.com/polyml/polyml/blob/master/libpolyml/xcall_numbers.h) contains the library call numbers used by the ML part of the code.

##### Foreign-Function interface

The run-time system contains support functions for the foreign function interface but much of the work is now done by the code generator part of the compiler for the x86 and ARM64 architectures.  Previously libffi was used but that is now only needed for the architectures which require the byte-code interpreter.  The support files are [polyffi.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/polyffi.cpp) and [polyffi.h](https://github.com/polyml/polyml/blob/master/libpolyml/polyffi.h).

##### Poly/ML extensions

Poly/ML has a number of extensions that are not part of the standard language or library.  There are also some run-time support functions needed by the compiler mainly to deal with the creation of machine code.  [poly_specific.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/poly_specific.cpp) and [poly_specific.h](https://github.com/polyml/polyml/blob/master/libpolyml/poly_specific.h) contain these as well as a few additional functions.

[sharedata.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/sharedata.cpp) and [sharedata.h](https://github.com/polyml/polyml/blob/master/libpolyml/sharedata.h) contain the code to implement the [`PolyML.shareCommonData`](https://www.polyml.org/documentation/Reference/PolyMLStructure.html#shareCommonData) function.

[profiling.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/profiling.cpp) and [profiling.h](https://github.com/polyml/polyml/blob/master/libpolyml/profiling.h) support profiling through functions in the `PolyML.Profiling` structure.

 [objsize.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/objsize.cpp) and [objsize.h](https://github.com/polyml/polyml/blob/master/libpolyml/objsize.h) implement the functions that return information about data structures.  These are `PolyML.objSize`, `PolyML.showSize` and `PolyML.objProfile`.

The Standard Basis Library contains functions to send signals but no mechanism to handle them.  Poly/ML provides a [`Signal.signal`](https://www.polyml.org/documentation/Reference/Signal.xml) function to do this and the support for it is in [sighandler.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/sighandler.cpp) and [sighandler.h](https://github.com/polyml/polyml/blob/master/libpolyml/sighandler.h) .

There is a mechanism to provide information about the run-time system through functions in the [`PolyML.Statistics`](https://www.polyml.org/documentation/Reference/PolyMLStatistics.html) structure.  This is implemented in [statistics.cpp](https://github.com/polyml/polyml/blob/master/libpolyml/statistics.cpp) and  [statistics.h](https://github.com/polyml/polyml/blob/master/libpolyml/statistics.h).
