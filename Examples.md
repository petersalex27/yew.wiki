# Examples

<details>
<summary><h2>Compiler Commands</h2></summary>

Compiler commands provide finer control over various stages and scopes of compilation

</details>

<details>
<summary><h2>Definitions</h2></summary>

#### Bool Data Type
```hs
open Bool : Type
  True
  False
```

#### Boolean Logic
```hs
public (and), (or) : Bool -> ..!Bool -> Bool
public not : Bool -> Bool

-- short circuit when True for first arg
True or _ = True
False or x = x

-- short circuit when False for first arg
False and _ = False
True and x = x

-- boolean not
not True = False
not False = True
```

#### Identity Data Type
```hs
open (=) : a -> b -> Type where
  Refl : {x : a} -> x = x
```

#### Natural Number Data Type
```hs
open Nat : Type where
  0 : Nat
  Succ : Nat -> Nat
```

#### a-List Definition
```hs
open (List) : Type -> Nat -> Type where
  [] : a List 0
  (::) : a -> a List n -> a List (Succ n)
```

#### Functor trait, map, append, filter, foldl
```hs
open trait Functor (f : Type -> Type) where
  map : (a -> b) -> f a -> f b

open Functor of (List) where
  map f (x::xs) = f x :: map f xs

public (++) : a List {n1} -> a List {n2} -> a List {n1+n2}
[] ++ xs2 = xs2
(x::xs) ++ xs2 = x::(xs ++ xs2)

public filter : (predicate: a -> Bool) -> a List n -> (m ** a List m)
filter _ [] = 0 ** []
filter pred (x::xs), with filter pred xs in
  _, with (_ ** xs') = 
    if (pred x) then (_ ** x::xs') else (_ ** xs')
```
</details>

<details>
<summary><h2>Common Data Structures</h2></summary>

#### a-Stack
```hs
public (Stack) : Type -> Nat -> Type where
  public NewStack : {a : Type} -> a Stack 0
  TheStack : {a : Type} -> List a n -> a Stack n

public (.push) : a Stack n -> a -> a Stack (Succ n)
(TheStack xs).push x = TheStack (x::xs)

public (.pop) : a Stack (1+n) -> (a Stack n, a)
(TheStack (x::xs)).pop = (TheStack xs, x)

public (.len) : {n : Nat} -> a Stack n -> Nat
stack.len = n
```

#### a-Tree
```hs
open (Tree) : Type -> Type where
  Leaf : a -> a Tree
  Branch : a -> a Tree -> a Tree

(.add)
(.get)
(.remove)
(.
```

</details>

<details>
<summary><h2>Proofs</h2></summary>

### Proving 5 = 5
```hs
fiveIsFive : 5 = 5
fiveIsFive = Refl
```

### Proving function application preserves identity
```hs
cong : (f : t -> u) -> a = b -> f a = f b
cong _ Refl = Refl
```

### Proving additive identity
The following definition of `(+)` is assumed (prec. and assoc. are assumed standard)
```hs
(+) : Num n => n -> n -> n
0 + x' = x'
y + (Succ x) = Succ (y + x)
```

#### Proving 0 + x = x
```hs
leftAdditiveIdentity : Num n => (x : n) -> 0 + x = x
leftAdditiveIdentity x = Refl
```

#### Proving x + 0 = x
```hs
rightAdditiveIdentity : Num n => (x : n) -> x + 0 = x
rightAdditiveIdentity 0 = Refl
rightAdditiveIdentity (Succ k) = cong Succ (rightAdditiveIdentity k)
```
</details>