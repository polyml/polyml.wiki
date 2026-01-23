# Bootstrap

Although the run-time system is written in C++ and only requires a suitable compiler to build the code the rest of the Poly/ML system, the compiler and libraries, are written in ML itself.  This poses a problem: the compiler can only be compiled if there is an existing compiler.

The solution for this is to provide a version of the compiler as part of the source and bootstrap from that.

There are actually two versions of the compiler, [bootstrap64.txt](https://github.com/polyml/polyml/blob/master/bootstrap/bootstrap64.txt) for 64-bit platforms and [bootstrap32.txt](https://github.com/polyml/polyml/blob/master/bootstrap/bootstrap32.txt) for 32-bit platforms including [[Compact 32-bit|Compact32Bit]]. 

These are text files that have been exported using the `PolyML.exportPortable` function.  They contain code for the byte-code interpreter and are byte-order independent so apart from the word length they will work on any platform.

They are, though, interpreted code and the aim of the bootstrap process is to produce working systems using the native machine code on those architectures, the X86 and ARM64, supported by code-generators in the compiler.

Cross-compilation, where the host and target architectures are different, is not usually a problem if the code for the target architecture is written out to the filing system.  Poly/ML, though, is designed as an interactive system and as a result the usual mode of operation is to generate code into memory and execute at least some of it immediately.

The solution is to go through a process in which interpreted byte code and newly generated native machine code can co-exist.  This is achieved by having the code-generator for the byte-code interpreter add small pieces of native machine code to the interpreted code.  The byte code interpreter treats these as NO-OPs but if they are executed as native machine code they execute a [[trap|Trap]] and enter the run-time system.  This then runs the byte-code interpreter.

These `ENTERINT` (enter interpreter) sequences are inserted at the start of a piece of interpreted code, so that a call from machine code to byte code will work; after every function call in the interpreted code, in case the code being called is machine code and at the start of an exception handler in byte code, in case a machine code function raises an exception.

The `ENTERINT` sequences differ between architectures since they are native machine instructions so the byte code in the bootstrap64.txt and bootstrap32.txt files does not contain any.  The first phase is the bootstrap is to build a complete compiler and libraries with the appropriate sequences for the target architecture.  At this stage everything is still interpreted.

Once that phase is complete the next step is to build a version of the compiler to generate the final native machine code.  Because the interpreted code now has ENTERINT instructions where necessary it is possible for machine code that is generated to call interpreted code and vice versa.

At the end of this phase the compiler is able to generate machine code but the compiler itself is still interpreted.  The final phase of the bootstrap is to compile the compiler itself and to produce a version that is fully machine code.  This final version is then written out as an object module using `PolyML.export`.

### Compiler version changes

The initial bootstrap files, bootstrap32.txt and bootstrap64.txt are large and although implemented as text files they are essential binary data so they are not often updated.  The interface to the compiler does change slightly over time and that can affect the library files.  There are some files in the basis directory that are needed to provide compatibility with the original version of the compiler in these files.  For example, [FinalPolyML.590.sml](https://github.com/polyml/polyml/blob/master/basis/FinalPolyML.590.sml). At some stage new versions of bootstrap32.txt and bootstrap64.txt will be produced and these will no longer be needed.

### ENTERINT instruction sequences

The sequence of machine instructions used for ENTERINT differs between architectures.  Currently only the X86 and ARM64 are supported but if in the future support for a new architecture is envisaged there will be a need for additional ENTERINT sequences.  This has implications for the interpreter since it must treat these as NO-OPs and so must be able to distinguish them from other opcodes.  It is possible that the appropriate instruction sequence is already in use by the interpreter for other purposes. 

The simple solution is to change the code-generator for the interpreter and the interpreter itself to free up the wanted opcode.


