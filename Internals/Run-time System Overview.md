### Run-time System Overview

Most of the Poly/ML system is written in Standard ML but there are some parts which are needed to support ML and need to be written in another language.  This forms the run-time system and is written mostly in C++ with small parts in assembly language.

The run-time system is needed for two purposes.  One case is for storage management such as garbage-collection.  The other case is to provide an interface to the operating system such as file access.

##### General definitions and support

globals.h
[rtsentry.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/rtsentry.cpp#L1) and [rtsentry.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/rtsentry.h#L1) contain functions to support run-time system calls from ML.  All these functions are declared as external and will be found by the linker.  However when an external reference is first created or if a reference is read in, such as from a saved state, the external references have to be found explicitly.  In Windows external references are defined as `__declspec(dllexport)`.  This can cause problems with the code browser in Visual C++ and the entry in [cpp.hint](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/cpp.hint#L1) is intended to avoid this.

rts_module.cpp
rts_module.h


[run_time.cpp](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/run_time.cpp#L1) and [run_time.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/run_time.h#L1) provide support functions for the rest of the run-time system, in particular for raising ML exceptions.  When an ML exception is raised a C++ exception is thrown. [noreturn.h](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/noreturn.h#L1) defines the `NORETURNFN` macro that indicates that a function raises a C++ exception rather than returning normally.

save_vec.cpp
save_vec.h
scanaddrs.cpp
scanaddrs.h
sys.h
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

os_specific.h
unix_specific.cpp
windows_specific.cpp
process_env.cpp
process_env.h
timing.cpp
timing.h
errors.cpp
errors.h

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
