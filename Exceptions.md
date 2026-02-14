# Exceptions

Standard ML provides a mechanism for raising and catching exceptions.  There are a number of pre-defined exceptions and new exceptions can be defined.

### Exception Declarations

New exceptions can be created with the exception declaration.  An exception may have an argument.  Exceptions are constructors.  Applying a constructor to its argument type creates a value of type `exn`, sometimes referred to as an *exception packet*.  As with datatypes, an exception constructor can be used with pattern matching to test the exception packet and extract the value of the argument.

Exceptions, though, differ from datatypes in crucial ways.  An exception declaration may be used to give a new name for an existing exception.  e.g.

`exception Foo = Match`

This new exception is in all respects identical to the original exception.  This complicates pattern matching. With a datatype all the constructors are distinct so that if a value matches one constructor it cannot then match another.  This is not the case for exceptions. 

An exception can be created inside a function and each time the function is evaluated a different, distinct exception is made.  e.g.

`fun f x = let exception foo of 'a in raise foo x end`

This means that executing an exception declaration has to have an effect at run-time.  Each exception is represented by a unique value and the easiest way to do that is to allocate a new [[mutable|MutableData]] value.  The pre-defined exceptions, e.g. `Match` and `Fail`, are represented by small tagged integers see [libpolyml/sys.h](https://github.com/polyml/polyml/blob/master/libpolyml/sys.h) and [INITIALISE_.ML](https://github.com/polyml/polyml/blob/96731d698d008633ce52dfba9f57df09140c99c2/mlsource/MLCompiler/INITIALISE_.ML#L509).  All the others are represented by references (`ref`).  The value held in the reference is a function to print the value of the argument, allowing an exception packet to be printed even if the actual exception is not known.

Using a reference in this way allows the pattern matching code to check whether an exception matches by a simple bit-wise equality.  This works equally for the pre-defined exceptions.

### Exception packets

Applying an exception constructor to its argument creates an exception packet, a value of type `exn`.  For nullary exceptions, those such as `Match` that do not have arguments, this occurs when the exception is used in a context that requires a value.  An exception packet is a tuple with four fields i.e. a word cell containing four words.  

The first word is the exception identifier: the value created by the exception constructor.

The second word is a string containing the name of the exception.  This is used if the exception packet needs to be printed and is returned as the result of a call to the `General.exnName` function.  

The third word is the value of the exception argument.  For nullary exceptions this is (tagged) zero.

The fourth word is the location where the exception was raised.  This is an option value so may be NONE if there is no location information.  The location information can be extracted by `PolyML.Exception.exceptionLocation`.

### Raising and Handling Exceptions

An exception is raised by loading the address of the exception packet into a specific register and jumping to the address of the nearest exception handler.  The code for the exception handler does a pattern match on the value in the exception packet and either continues with normal execution or reraises the exception by jumping to the next exception handler.

Each thread has its own chain of exception handlers.  The most recent handler is indicated by the value of the *handler register*, actually a value in the [[TaskData|TaskData]] object.  This points at a pair of values in the current stack.  The pair consists of the address of the code for the handler and the address, on the stack, of the next handler in the chain.  Setting up a handler therefore involves pushing the current value of the handler register and the address of the handler code onto the stack and updating the handler register to point to this pair.  If the handled code returns without raising an exception this pair is removed and the handler register is restored to its original value.


