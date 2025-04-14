### TaskData

When a thread is created the run-time system allocates an area of C-memory which contains information about the thread.

TaskData objects are not directly allocated.  Instead there are sub-classes for each of the different architectures supported by Poly/ML.  For the X86, there is a [`X86TaskData`](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/x86_dep.cpp#L191C7-L191C18) class, for the ARM64 the [`Arm64TaskData`](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/arm64.cpp#L127) class and for the interpreted version the [`IntTaskData`](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/libpolyml/interpreter.cpp#L64) class.

##### AssemblyArgs

For both the X86 and ARM64 versions the sub-class object contains a C struct defined in both cases as `AssemblyArgs`.   When a thread is executing ML-code one of the machine registers, ebp/rbp on the X86 or X26 on the ARM64, points to this area.  

The format of this area is bound into the code-generator for the architecture.  It contains a register save area and also the addresses of entry points in the assembly code that are used when entering [[trap functions|Trap]].


