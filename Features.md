# Yew: <s>Some of the</s> Features

A brief overview of (some of) the features in Yew.

<hr />

## Type/Value Dependencies
One of the most fundamental features of Yew is its type system. From it, Yew's expressiveness and safety largely originate. Beyond being able to describe how one value relates to another value--as traditional ("traditional" meaning C-like, I guess?) functions do--the type system additionally enables polymorphism, type constructors, and "dependent-types" (types that depend on value-parameter/parameter(s)).

<details>
<summary><h3>Value × Value</h3></summary>

Standard function types, a map between the _values_ of each type

Traditional programming language functions, e.g., `int strlen(const char *)` in C, define a dependency on two values; in the C example, the `int` return _value_ depends on the _value_ of the char pointer. The C example could be translated into Yew as:
```hs
strlen : Unsafe.Pointer Char -> Int
```
</details>

<details>
<summary><h3>Type × Value<h3></summary>

Polymorphic function types, a map from a _type_ to a _value_.

Languages that support parameterized types, e.g., the parameterized function type `Len[T any](slice []T) int` in Go, define a dependency between a type and a value (in this case the value is a value depending on another value, i.e., a function). In this example, the value `Len[A](slice A)` depends on the choice of type `A`. The Go example could be translated into Yew as:
```hs
len : {a : Type} -> List a n -> Int
```
</details>

<details>
<summary><h3>Type × Type</h3></summary>

Type constructors, a map from a _type_ to a _type_.

Languages that support functions between types (type constructors), e.g., the type constructor `Maybe :: * -> *` in Haskell, define a dependency between a type and a type. In this example the type `Maybe a` depends on the choice of type `a`. The Haskell example could be translated into Yew as:
```hs
Maybe : Type -> Type
```
</details>

<details>
<summary><h3>Value × Type</h3></summary>

Dependent types, a map from a _value_ to a _type_.

Languages that support functions from a value to a type--sorry, I have no examples from common languages off the top of my head--define a dependency between a _value_ and a _type_. As an example, in Yew, we can define a type for n-length string lists as follows:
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
... the lack of common languages supporting dependent-types foreshadows ...

</details>

<hr />

### ... Termination Checking?
The lack of common languages supporting dependent-types suggest deeper issues. A more thorough explanation of the problem can be found in [Background & Resources].

- TODO

[Background & Resources]:/petersalex27/yew/wiki/Background-and-Resources/#terminationtotality-checking