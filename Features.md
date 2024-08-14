# Yew: ~~Some of the~~ Features

A brief overview of (some of) the features in Yew.

<hr />

## Type/Value Dependencies
One of the most fundamental features of Yew is its type system. From it, Yew's expressiveness and safety largely originate. Beyond being able to describe how one value relates to another value--as traditional ("traditional" meaning C-like, I guess?) functions do--the type system additionally enables polymorphism, type constructors, and "dependent-types" (types that depend on value-parameter/parameter(s)).

<hr />

### Value × Value: standard function types
Traditional programming language functions, e.g., `int strlen(const char *)` in C, define a dependency on two values; in the C example, the `int` return _value_ depends on the _value_ of the char pointer. This is a "value-value" dependency.
```hs
strlen : Unsafe.Pointer Char -> Int
```

<hr />

### Type × Value: polymorphic function types
Languages that support parameterized types, e.g., the parameterized function type `Len[T any](slice []T) int` in Go, define a dependency between a type and a value (in this case the value is a value depending on another value, i.e., a function). In this example, the value `Len[A](slice A)` depends on the choice of type `A`. In Yew, the Go example could be written as:
```hs
len : {a : Type} -> List a n -> Int
```

<hr />

### Type × Type: type constructors
Languages that support functions between types (type constructors), e.g., the type constructor `Maybe :: * -> *` in Haskell, define a dependency between a type and a type. In this example the type `Maybe a` depends on the choice of type `a`. In Yew, the Haskell example could be written as:
```hs
Maybe : Type -> Type
```

<hr />

### Value × Type: dependent types
Languages that support functions from a value to a type--sorry, no examples from common languages that I know of--define a dependency between a value and a type. As an example, in Yew, we can define a type for n-length string lists as follows:
```hs
-- `StrList n` constructs a type for the list of strings of length n
--
-- `EmptyStrList` constructs an empty string list with type `StrList 0`
--
-- `ConsStrList x xs` constructs a list of strings of length `n + 1`, 
-- prepending `x` to `xs` where xs is a string list with length n
StrList : Uint -> Type where
  EmptyStrList : StrList 0
  ConsStrList : String -> StrList n -> StrList (n + 1)
```

<hr />