# RunCall

```
structure RunCall:
  sig
    exception Bind
    exception Conversion of string
    exception Div
    exception Fail of string
    exception Interrupt
    exception Match
    exception Overflow
    exception Size
    exception Subscript
    exception SysErr of string * LargeWord.word option
    exception Thread of string
    exception XWindows of string
    val addOverload: ('a -> 'b) -> string -> unit
    val allocateByteMemory: word * word -> 'a
    val allocateWordMemory: word * word * 'a -> 'b
    val byteVectorCompare: 'a * 'a * word * word * word -> int
    val byteVectorEqual: 'a * 'a * word * word * word -> bool
    val bytesPerWord: word
    val clearMutableBit: 'a -> unit
    val isShort: 'a -> bool
    val loadByte: 'a * word -> 'b
    val loadByteFromImmutable: 'a * word -> 'b
    val loadNativeWord: 'a * word -> LargeWord.word
    val loadPolyWord: 'a * word -> LargeWord.word
    val loadUntagged: string * word -> word
    val loadWord: 'a * word -> 'b
    val loadWordFromImmutable: 'a * word -> 'b
    val memoryCellFlags: 'a -> word
    val memoryCellLength: 'a -> word
    val moveBytes: 'a * 'a * word * word * word -> unit
    val moveWords: 'a * 'a * word * word * word -> unit
    val pointerEq: 'a * 'a -> bool
    val rtsCallFast0: string -> unit -> 'a
    val rtsCallFast1: string -> 'a -> 'b
    val rtsCallFast2: string -> 'a * 'b -> 'c
    val rtsCallFast3: string -> 'a * 'b * 'c -> 'd
    val rtsCallFast4: string -> 'a * 'b * 'c * 'd -> 'e
    val rtsCallFull0: string -> unit -> 'a
    val rtsCallFull1: string -> 'a -> 'b
    val rtsCallFull2: string -> 'a * 'b -> 'c
    val rtsCallFull3: string -> 'a * 'b * 'c -> 'd
    val rtsCallFull4: string -> 'a * 'b * 'c * 'd -> 'e
    val rtsCallFull5: string -> 'a * 'b * 'c * 'd * 'e -> 'f
    val setDefaultIntTypeArbitrary: bool -> unit
    val storeByte: 'a * word * 'b -> unit
    val storeByteInitialise: 'a * word * 'b -> unit
    val storeNativeWord: 'a * word * LargeWord.word -> unit
    val storePolyWord: 'a * word * LargeWord.word -> unit
    val storeUntagged: string * word * word -> unit
    val storeWord: 'a * word * 'b -> unit
    val storeWordInitialise: 'a * word * 'b -> unit
    val touch: 'a -> unit
    val unsafeCast: 'a -> 'b
  end
```

The RunCall structure is created during the [initialisation phase](https://github.com/polyml/polyml/blob/e266a93fe8fe62c1121353560110727770ca7660/mlsource/MLCompiler/INITIALISE_.ML#L298) before compiler begins to compile the basis library.  It consists of an assortment of functions and exceptions that are needed within the basis library itself.

The functions in it are not suitable for user-level programming and unless they are used with care it is easy to crash Poly/ML.
