# Datatypes

Declaring a datatype in ML creates a new type, distinct from any others, and also adds constructors to the value environment.

Poly/ML compiles a datatype binding so as to use the least memory for values of the type while allowing different variants to be distinguished without too much code.

The general form of a datatype is with multiple constructors.  Values of the datatype are a union of the types of each of the constructors but ML requires that these must be able to be distinguished at run-time.  This can be done in various ways depending on the kinds of values.

### Representation of the Values of a Datatype

The code to determine the representation of a datatype is in [DATATYPE_REP.ML](https://github.com/polyml/polyml/blob/master/mlsource/MLCompiler/DATATYPE_REP.ML).

The first phase of this code is to examine the form of each constructor and its argument if it has one. 

*Nullary* constructors are constructors that have no argument.  Examples are the `nil` constructor of the `list` type and the `NONE` constructor of the `option` type. 

*Unary* constructors are constructors that have an argument.

If there is only one constructor there is no need to distinguish between values. In that case Poly/ML implements values of the datatype directly as values of the constructor type. There is no run-time overhead for using such a datatype.

If all the constructors are nullary, such as `datatype colour = Red | Green | Blue`, each constructor is represented by a tagged integer.

When there is a single unary constructor but there are one or more nullary constructors, a compact representation can be used.  The nullary constructors are represented as tagged integers and they can be distinguished from the unary constructor using the [[tag bit|Tag]].  An example is the list type, defined as

 `datatype 'a list = nil | :: of 'a * 'a list`.

In this case, where the argument of the unary constructor is known to be a tuple, the tuple alone is used as the value since it will be the only value that can be an address.  Otherwise a single word cell is used to hold the value.

The more general case requires each value to be represented as a tuple.  The first word contains a tagged integer that identifies the constructor that created it.  Generally the second word will contain the argument that was passed to the constructor. For nullary constructors this not required.  If the constructor argument is known to be a tuple the tuple itself is copied into second and subsequent words.

### Implementation of Value Constructors

Unary constructors are implemented as triples of a *constructor* function that takes the argument and constructs a value of the datatype, a *test* function that tests whether a value of the datatype corresponds to that variant and a *destructor* function that extracts the argument from the datatype if the *test* has returned `true`.  Nullary constructors are pairs consisting of the value for that constructor and a test function as with unary constructors.

The *test* and *destructor* functions are only used by the pattern matching code and cannot be accessed by normal ML code.  ML allows the *constructor* function to be used as a normal value. 

The pattern matching code generates function calls for all these cases even though they are really very simple code.  It passes the responsibility for simplifying this to the back-end of the compiler which almost always expands the function calls inline.  The reason for making this split of responsibility is that the pattern match code cannot always be aware of the implementation of a datatype and therefore exactly what code needs to be generated.

Consider the following code:

`structure S1 = struct type t = bool datatype s = A | B of t end`

`structure S2 = struct type t = int * int datatype s = A | B of t end`

These both match the same signature so can both be passed to the same functor yet the implementations of the datatype are subtly different.  Pattern matching code in the functor needs to be handle either case.  Since functors are themselves normally inlined all this is sorted out by the back-end.

### Implementation of Datatypes

Datatypes are largely compile-time entities but there are some run-time components associated with a datatype itself.  These are part of the structure value that is passed as an argument to a functor or returned from it.  Equality and print functions are compiled for the datatype when it is declared.  The print function is stored in a reference and can be modified if a user-defined pretty printer  is added for the datatype.


