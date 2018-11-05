This is a central place of documentation for the state of the implementation of the [new type system](https://github.com/eclipse/mita/issues/50).

# Ad-hoc polymorphism

## Constraint Generation 

Writing the following functions:

```typescript
fn f(a: A, b: B): C {} // "name" is f__A_B
fn f(d: D, e: E): F {} // "name" is f__C_D
```

Gives us the following type information:

```haskell
f__A_B :: (A, B) -> C
f__D_E :: (D, E) -> F
class F_class (a, b) where
  f :: a -> b
instance F_class ((A, B), C) where
  f = f__A_B
instance F_class ((D, E), F) where
  f = f__D_E
functionParameters.a :: A
functionParameters.b :: B
functionParameters.d :: D
functionParameters.e :: E
```

Calling then works as follows (named parameters not yet implemented):

```typescript
f(a1, b1)
f(b=b1, a=a1)
```

creates these constraints:

```haskell
(a1, b1) <: (a, b)
f(a1, b1) :: F_class ((a, b), c) => c

b1 <: (:t b) -- where :t is the type of the parameter b in f(b=...), resolved using the function parameter scope
a1 <: (:t a)
f(b=b1, a=a1) :: F_class (Unordered (b, a), c) => c
```

or a bit more verbose:

```
newvar X, Y, Z
f(a1, b1) :: Z
a1 <: X
b1 <: Y
((X, Y), Z) instanceof F_class resolving Z

// respectively 
newvar X, Y, Z
f(b=b1, a=a1) :: Z
(typeof b) = X
(typeof a) = Y
b1 <: X
a1 <: Y
((X, Y), Z) unordered_arguments_instanceof F_class resolving Z
```

## Resolution

Given a function type class constraint `(C, d) instanceof F_class` with these definitions (instances are stored besides the class during inference):
```haskell
f__A_B :: A -> B
f__x_D :: \x. x -> D

class F_class (a, b) where
  f :: a -> b
instance F_class (A, B) where
  f = f__A_B
instance F_class (x, D) where
  f = f__x_D
```

If any candidate is an exact match, use that, otherwise, for each candidate `f_* :: a -> b`: 
- if `f_*` is a type scheme (`\x. x -> D`), instantiate it
- if `C <: a` `f_*` is a valid candidate
- if we can unify `C` and `a`, `f_*` is a valid candidate
- otherwise discard it

We then sort valid candidates by some distance measure and take the least one to allow more specific instances to be taken before more general ones. Especially this makes universal functions like `id :: \x. x -> x` to be taken only if no explicit instance is available.

After all of that we resolve the return type by adding a constraint `b <: d`.

## Named Parameters

### Order

Restoring order should be easy enough: We only need it when resolving type classes, and at that point we have all functions resolved. We also know all types of all arguments. The only thing left is to make the argument sorting function more flexible to take a `List<T>` and a function `T -> Argument` instead of a `List<Argument>`.

### Ambiguity

Named parameters can be ambiguous. Consider for example:

```typescript
fn id(x: int32): int32 { return x };
fn id(x: string): string { return x };

fn foo() {
  let a = id(x=10);
}
```

Not only do we create a type class for `id`, we might also need to create one for `x`. On the other hand if the parameter is not ambiguous we actually get more information, since then only one function has this parameter. Sadly this information is inaccessible during constraint generation since the function might be in a different resource. This could be considered during type class resolution, but it's probably not necessary.

# TODO:
- Types: float, double, bool are poorly handled, I only did ints so far. Should be straight forward though.
- Improve ad-hoc polymorphism <-> subtype coercions:
    - Currently we do 4 iterations of resolving subtypes and resolving type classes
    - Find a better criteria on when to stop
- Everything in the ticket
- Substitution application is sort-of slow, maybe check for free vars in substitution first before calling replace on a type
- Ctrl+f "TODO"
- Ctrl+f "Todo"
- Ctrl+f "right now"

# Notes:
PreventRecursionAdapter in org.eclipse.mita.base.typesystem.infra.MitaResourceSet is there since if you call eContainer on a proxy it tries to resolve it, loading the resource etc. This is done even though we didn't *install* proxies: the objects still get marked as such. One thing we should do here is actually unmark proxies as soon as we resolve. Right now the method `resolveReference` in ProgramConstraintFactory does *set* the reference if it finds only one candidate, but it doesn't resolve the proxy status. This probably isn't a good idea though since there might be more than one reference...


