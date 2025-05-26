### Run-time System Overview

Most of the Poly/ML system is written in Standard ML but there are some parts which are needed to support ML and need to be written in another language.  This forms the run-time system and is written mostly in C++ with small parts in assembly language.

The run-time system is needed for two purposes.  One case is for storage management such as garbage-collection.  The other case is to provide an interface to the operating system such as file access.

The run-time system is put together as a sharable library in the libpolyml directory.  There is one exception, polystub.c, which is found in libpolymain.

##### General definitions and support

[globals.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/globals.h#L1) contains definitions of the fundamental types used in the run-time system particularly the PolyWord and PolyObject classes.

[rtsentry.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/rtsentry.cpp#L1) and [rtsentry.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/rtsentry.h#L1) contain functions to support run-time system calls from ML, in particular a global table that allows the address of an entry point to the run-time system call to be found from its name.  Each run-time function call is declared as external and when an object file containing ML code is linked with the run-time system as a library the linker will make the connections.  However when an external reference is first created or if a reference is read in, such as from a saved state, the external references have to be found explicitly.  In Windows external references are defined as `__declspec(dllexport)`.  This can cause problems with the code browser in Visual C++ and the entry in [cpp.hint](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/cpp.hint#L1) is intended to avoid this.

Some sections of the run-time system need to maintain pointers to ML data structures and these must be treated as roots for the garbage collector. [rts_module.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/rts_module.cpp#L1) and [rts_module.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/rts_module.h#L1) define the RtsModule class and associated functions that support that. 

[run_time.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/run_time.cpp#L1) and [run_time.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/run_time.h#L1) provide support functions for the rest of the run-time system, in particular for raising ML exceptions.  When an ML exception is raised a C++ exception is thrown. [noreturn.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/noreturn.h#L1) defines the `NORETURNFN` macro that indicates that a function raises a C++ exception rather than returning normally.

save_vec.cpp
save_vec.h
scanaddrs.cpp
scanaddrs.h
[sys.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/sys.h#L1) contains exception identifiers for exceptions that can be raised within the run-time system.  In older versions of the Poly/ML system this contained a much wider range of definitions.
diagnostics.cpp
diagnostics.h

[polystring.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/polystring.cpp#L1) and [polystring.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/polystring.h#L1) contain functions to convert between the Poly/ML strings and C strings. There are also functions to support Unicode strings on Windows.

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

memmgr.cpp
memmgr.h
osmem.h
osmemunix.cpp
osmemwin.cpp
heapsizing.cpp
heapsizing.h

##### Garbage collection

The garbage collector manages the heap by periodically clearing out cells that are no longer reachable.  The remaining cells are compacted are their addresses updated.  Although the garbage collector itself is multi-threaded it requires all the threads running ML or other parts of the run-time system to first be suspended.

The overall top-level of the garbage collector is in [gc.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc.cpp#L1) and [gc.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc.h#L1).

[quick_gc.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/quick_gc.cpp#L1) is the minor garbage collector.  This is run whenever the heap is full and copies reachable cells from allocation areas into longer-term areas.  Mutable and immutable cells are copied to separate areas.  Mutable cells in these areas are scanned during subsequent minor collections but space in these areas is not recovered by subsequent minor collections.

Over time more and more space is used by these target areas and a full garbage collection is required.  This is a *mark-sweep* collector and runs as several phases.

The first phase involves marking all reachable data and the code for this is found in [gc_mark_phase.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_mark_phase.cpp#L1).  This phase first sets the mark bit in the length word of reachable cells and then converts this into a bit map using code in [bitmap.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/bitmap.cpp#L1) and [bitmap.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/bitmap.h#L1). 

After this there is a phase that checks for *weak* references, [gc_check_weak_ref.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_check_weak_ref.cpp#L1). 

The next phase involves compacting the memory by copying live cells into memory that was occupied by unreachable cells: [gc_copy_phase.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_copy_phase.cpp#L1).  Finally the addresses of cells that have been moved are updated to point to their new locations: [gc_update_phase.cpp.](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_update_phase.cpp#L1)

If memory is extremely short the garbage collector runs a *sharing pass*,  [gc_share_phase.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_share_phase.cpp#L1), before the mark phase.  This attempts to recover space by merging cells that contain the same data, in a similar way to `PolyML.shareCommonData`.   This is very expensive and avoided if possible.

There are several support modules for the garbage collector.  Each phase of the collector is multi-threaded although phases do not overlap.  Support for this is in [gctaskfarm.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gctaskfarm.cpp#L1) and [gctaskfarm.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gctaskfarm.h).   Information about the progress of the collection is made available to other processes through code in [gc_progress.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_progress.cpp#L1) and [gc_progress.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/gc_progress.h#L1).  Because all ML threads are suspended during garbage collection this information is not available to the current process.  

Debugging the garbage collector is often difficult because problems can occur at some point after the garbage collection has completed and when normal ML execution has resumed.  It is possible to enable extra checking, in [check_objects.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/check_objects.cpp#L1) and [check_objects.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/check_objects.h#L1) by means of command line options.

##### Architecture-specific

machine_dep.h
x86_dep.cpp
x86assembly_gas32.S
x86assembly_gas64.S
x86assembly_masm32.S
x86assembly_masm64.S
arm64.cpp
arm64assembly.S
bytecode.cpp
bytecode.h
interpreter.cpp
int_opcodes.h

##### Concurrency

Concurrency is mainly dealt with by [processes.cpp](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/processes.cpp#L1) and [processes.h](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/processes.h#L1). On Unix-like systems this is through the `pthreads `library whereas on Windows system library calls are used.  

[locking.cpp](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/locking.cpp#L1) and [locking.h](https://github.com/polyml/polyml/blob/ddc2ebf8d1eeba4143e915d863074d6b442cae3a/libpolyml/locking.h#L1) contain definitions of mutexes and condition variables that are used internally in the rest of the run-time system.  They were originally written before the wide-spread availability of suitable standard C++ libraries for concurrency and it may well be worth replacing the code with these.

##### Arithmetic

[arb.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/arb.cpp#L1) and [arb.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/arb.h#L1) handle arbitrary precision arithmetic.  As well as being used for long-format values for ML code there are functions that are used elsewhere in the run-time system for arbitrary precision values, such as for time values.

[reals.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/reals.cpp#L1) and [reals.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/reals.h#L1) contain functions for floating point arithmetic.

##### Input-output and Networking

Input-output and file-handling are fundamentally different in Windows and Unix-like systems and there are separate implementations of the run-time support.  These hide the differences enabling the ML code to work in largely the same way on both platforms. There is a common header [basicio.h](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/basicio.h#L1) but the implementation for Posix is found in [basicio.cpp](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/basicio.cpp#L1) while support for Windows is in [winbasicio.cpp](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/winbasicio.cpp#L1).  There are some definitions in [io_internal.h](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/io_internal.h#L1) that are used in the input-output system and also other parts of the run-time system.

On Windows the functions that operate on file-names use the wide-character versions of the system calls to allow non-ASCII file names to be used.

One aspect of the implementation of the I/O system is that it is still implemented using a dispatch function.  This is a relic of a restriction that used to apply to run-time system calls.  Instead of having separate run-time system calls to handle different cases there is a single dispatch function, `PolyBasicIOGeneral` which takes an integer argument that specifies the particular operation.  The use of dispatch functions no longer applies this code may be rewritten in the future as has been done in other modules.

Support for network communications is very similar in Windows and Unix and the implementation is in [network.cpp](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/network.cpp#L1) and [network.h](https://github.com/polyml/polyml/blob/a84a640e645f77c9160672696a796d805858914d/libpolyml/network.h#L1). Support for IPV6 has been added as an extension.

##### Basis Library Support

process_env.cpp
process_env.h
timing.cpp
timing.h
[errors.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/errors.cpp#L1) and [errors.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/errors.h#L1) contain tables of system error codes and their string names.  These are used internally within the run-time system for some error messages and also  for the `OS` basis library structure.

A few structures in the basis library apply only to certain operating systems.  The [os_specific.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/os_specific.h#L1) header is used together with [unix_specific.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/unix_specific.cpp#L1) on Unix systems and [windows_specific.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/windows_specific.cpp#L1) on Windows.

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

##### X-windows

xcall_numbers.h
xwindows.cpp
xwindows.h

##### Foreign-Function interface

polyffi.cpp
polyffi.h

##### Poly/ML extensions

poly_specific.cpp
poly_specific.h
sharedata.cpp
sharedata.h
profiling.cpp
profiling.h
objsize.cpp
objsize.h
sighandler.cpp
sighandler.h
statistics.cpp
statistics.h
