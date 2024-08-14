# Yew: Features

A brief overview of (some of) the features in Yew.

## Types

## Type/Value Dependencies

### Value-Value
Traditional programming language functions, e.g., `int strlen(const char *)` in C, define a dependency on two values; in the C example, the `int` return _value_ depends on the _value_ of the char pointer. This is a "value-value" dependency.

### Type-Value
Languages that support parameterized types, e.g., the parameterized function type `Len[T any](slice []T) int` in Go, define a dependency between a type and a value (in this case the value is a value depending on another value, i.e., a function). In this example, the value `Len[A](slice A)` depends on the choice of type `A`.

### Type-Type
Languages that support functions between types (type constructors), e.g., the type constructor `Maybe :: * -> *` in Haskell, define a dependency between a type and a type. In this example the type `Maybe a` depends on the choice of type `a`.

### Value-Type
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