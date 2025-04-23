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

gc.cpp
gc.h
quick_gc.cpp
gc_mark_phase.cpp
gc_check_weak_ref.cpp
gc_copy_phase.cpp
gc_share_phase.cpp
gc_update_phase.cpp 
gctaskfarm.cpp
gctaskfarm.h
gc_progress.cpp
gc_progress.h
bitmap.cpp
bitmap.h
check_objects.cpp
check_objects.h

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

processes.cpp
processes.h
locking.cpp
locking.h

##### Arithmetic

[arb.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/arb.cpp#L1) and [arb.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/arb.h#L1) handle arbitrary precision arithmetic.  As well as being used for long-format values for ML code there are functions that are used elsewhere in the run-time system for arbitrary precision values, such as for time values.

[reals.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/reals.cpp#L1) and [reals.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/reals.h#L1) contain functions for floating point arithmetic.

##### Input-output and Networking

basicio.h
basicio.cpp
winbasicio.cpp
io_internal.h
network.cpp
network.h

##### Basis Library Support

process_env.cpp
process_env.h
timing.cpp
timing.h
[errors.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/errors.cpp#L1) and [errors.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/errors.h#L1) contain tables of system error codes and their string names.  These are used internally within the run-time system for some error messages and also  for the `OS` basis library structure.


A few structures in the basis library apply only to certain operating systems.  The [os_specific.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/os_specific.h#L1) header is used together with [unix_specific.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/unix_specific.cpp#L1) on Unix systems and [indows_specific.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/windows_specific.cpp#L1) on Windows.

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
