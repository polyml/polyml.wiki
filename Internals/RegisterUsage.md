# Register Usage

Compiled ML code cannot call directly to code written in other languages nor can ML functions be called directly.  ML code does not necessarily follow the standard conventions for function calls or register usage for the various platforms.

### X86/32

eax: First argument to function.  Result of function call.
ebx: Second argument to function.
edx: Closure pointer in call.
ebp: Points to [[AssemblyArgs|TaskData#AssemblyArgs]] structure within the [[TaskData|TaskData]] object
esp: Stack pointer.

ecx, esi and edi are general registers

### X86/64

rax:  First argument to function.  Result of function call.
rbx:  Second argument to function in native 64-bit; Heap base in [[Compact 32 bit|Compact32Bit]]mode.

rsi: Second argument to function in compact 32-bit; general register in native mode.
rcx:  General register
rdx:  Closure pointer in call.
rbp:  Points to [[AssemblyArgs|TaskData#AssemblyArgs]] structure within the [[TaskData|TaskData]] object
rsp:  Stack pointer.
r8:   Third argument to function
r9:   Fourth argument to function
r10:  Fifth argument to function
r15:  Memory allocation pointer

rcx, rdi and r11-r14 are general registers.

### ARM64

X0        First argument and return value

X1-X7     Second-eighth argument

X8        Indirect result (C), ML closure pointer on entry

X9-X15    Volatile scratch registers

X16-17    Intra-procedure-call (C).  Only used for special cases in ML.

X18       Platform register. Not used in ML.

X19-X23   Non-volatile (C).  Scratch registers (ML).

X24       Non-volatile (C).  Scratch register (ML).  Heap base in compact 32-bit.

X25       ML Heap limit pointer

X26       Points to [[AssemblyArgs|TaskData#AssemblyArgs]] structure within the [[TaskData|TaskData]] object.  Non-volatile (C).

X27       ML Heap allocation pointer.  Non-volatile (C).

X28       ML Stack pointer. Non-volatile (C).

X29       Frame pointer (C). Not used in ML

X30       Link register.

X31       Stack pointer (C).  Only used when calling C.  Also zero register.

Certain registers are defined as non-volatile in the standard linkage conventions.  ML code does not modify X18 or X29 and only uses X31, the stack pointer, when calling the run-time system or through the foreign-function interface.  Other registers are not saved across ML function calls.

###### Floating point registers:

V0        First argument and return value

V1-V7     Second-eighth argument

V8-V15    Non volatile. Not currently used in ML.

V16-V31   Volatile. Not currently used in ML.
