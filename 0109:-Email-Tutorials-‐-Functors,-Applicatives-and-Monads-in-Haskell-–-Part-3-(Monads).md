🎥 Video: [Functors, Applicatives and Monads in Haskell – Part 3](https://youtu.be/f1Y7vLakykk)

## 📚 Table of Contents

1. **Email 1098 – Recap: Functor vs Applicative**
2. **Email 1099 – What a Monad Solves**
3. **Email 730 – The “Half” Example**
4. **Email 731 – Why Functor Isn’t Enough Here**
5. **Email 732 – The Bind Operator (`>>=`) Intuition**
6. **Email 733 – Chaining Monadic Computations**
7. **Email 734 – Monad Type Class Definition**
8. **Email 735 – Implementing Monad for `Maybe2`**
9. **Email 736 – Why Monad Requires Applicative and Functor**
10. **Email 737 – Monads on Trees: The Big Idea**
11. **Email 738 – A Tree Function That Generates More Trees**
12. **Email 739 – Implementing Monad for `Tree`**
13. **Email 740 – What `Tree >>= g` Actually Does**
14. **Email 741 – Summary**
15. **Glossary**
16. **Quiz Questions (Table Format)**
17. **Quiz Options (Table Format)**

## **Email 1098 – Recap: Functor vs Applicative**

You started with this:

### Functor

* Takes a **normal function** `(a -> b)`
* Applies it inside a wrapper: `f a -> f b`

Example:

```haskell
fmap (+3) (Just 2)  -- Just 5
```

### Applicative

* Allows the **function itself** to be wrapped: `f (a -> b)`
* Applies it to a wrapped value: `f a -> f b`

Example:

```haskell
Just (+3) <*> Just 2  -- Just 5
```

## **Email 1099 – What a Monad Solves**

A Monad is also about applying a function to a wrapped value… but with a critical twist.

A **monadic function** has this shape:

```haskell
a -> m b
```

Meaning:

> It takes a plain value `a`, but returns a *wrapped* result `m b`.

So a Monad gives you a way to take:

* a wrapped input: `m a`
* and a monadic function: `a -> m b`
* and produce: `m b`

That “glue” is `>>=` (bind).


## **Email 730 – The “Half” Example**

The video defines something like:

```haskell
half x =
  if even x then Just (x `div` 2)
  else Nothing
```

So:

```haskell
half 4  -- Just 2
half 3  -- Nothing
```

This function returns a **Maybe** result (so it might fail).


## **Email 731 – Why Functor Isn’t Enough Here**

If you try:

```haskell
fmap half (Just 4)
```

What do you get?

`half` returns a Maybe already, so:

* `half 4` is `Just 2`

Then `fmap` wraps it *again*:

```haskell
fmap half (Just 4)  -- Just (Just 2)
```

But you usually don’t want `Just (Just 2)`.

You want it flattened to:

```haskell
Just 2
```

So we need something that:

1. applies the function inside
2. **and then flattens the result**

That’s what `>>=` does.


## **Email 732 – The Bind Operator (`>>=`) Intuition**

This is the key move:

```haskell
Just 4 >>= half
-- Just 2
```

Think like this:

* If the left side is `Nothing`, stop and return `Nothing`
* If it’s `Just x`, extract `x` and run `half x`

So bind is like:

> “Unwrap, apply a function that returns a wrapped value, and don’t double-wrap.”

The video calls it the “toilet plunger” because it “plunges” the value out, applies the function, and keeps the wrapper clean.

## **Email 733 – Chaining Monadic Computations**

Once you have bind, you can chain:

```haskell
Just 4 >>= half >>= half
```

Step by step:

* `Just 4 >>= half` → `Just 2`
* `Just 2 >>= half` → `Just 1`

If you go one more time:

```haskell
Just 4 >>= half >>= half >>= half
```

You get:

* `Just 1 >>= half` → `Nothing` (because 1 is odd)

So the chain automatically stops when it fails.


## **Email 734 – Monad Type Class Definition**

The core operation is:

```haskell
(>>=) :: m a -> (a -> m b) -> m b
```

Where `m` is your monad type (Maybe, List, Tree, etc.).

Modern Haskell also expects Monad to be Applicative + Functor.


## **Email 735 – Implementing Monad for `Maybe2`**

From earlier videos we had:

```haskell
data Maybe2 a = Just2 a | Nothing2
  deriving (Show)
```

The Monad instance is:

```haskell
instance Monad Maybe2 where
  Nothing2 >>= _ = Nothing2
  Just2 a  >>= f = f a
```

Notice:

* We **do not** wrap with `Just2` in the second case
* Because `f a` already returns a `Maybe2 b`

So bind is literally “apply f to the extracted value”.


## **Email 736 – Why Monad Requires Applicative and Functor**

The video hits an important modern rule:

> You can’t define `Monad` alone anymore.

Haskell requires:

* Functor
* Applicative
* then Monad

Because:

* Functor: basic mapping
* Applicative: structured function application
* Monad: sequencing where steps can depend on earlier results


## **Email 737 – Monads on Trees: The Big Idea**

Earlier you had a Tree:

```haskell
data Tree a
  = Tip a
  | Branch (Tree a) (Tree a)
  deriving (Show)
```

Functor applied a function to each Tip.
Applicative applied tree-of-functions to tree-of-values.

Now Monad says:

> “Each Tip value can be replaced by an entire Tree.”

So monadic binding for Tree is like “expand each leaf into a new subtree”.


## **Email 738 – A Tree Function That Generates More Trees**

The video defines a function like:

```haskell
g x =
  if x == 4 then Tip 99
  else Branch (Tip (x*2)) (Tip (x*4))
```

Examples:

```haskell
g 4   -- Tip 99
g 5   -- Branch (Tip 10) (Tip 20)
g 6   -- Branch (Tip 12) (Tip 24)
```

So each number can turn into either:

* a single leaf
* or a branching subtree


## **Email 739 – Implementing Monad for `Tree`**

The Monad bind should:

* If it’s a `Tip a`, just replace it with `f a`
* If it’s a `Branch l r`, recurse into both sides

```haskell
instance Monad Tree where
  Tip a >>= f = f a
  Branch l r >>= f = Branch (l >>= f) (r >>= f)
```

This is extremely natural: “walk the tree and substitute”.


## **Email 740 – What `Tree >>= g` Actually Does**

Let:

```haskell
x = Branch (Tip 4) (Branch (Tip 5) (Tip 6))
```

Then:

```haskell
x >>= g
```

Means:

* `Tip 4` becomes `Tip 99`
* `Tip 5` becomes `Branch (Tip 10) (Tip 20)`
* `Tip 6` becomes `Branch (Tip 12) (Tip 24)`

And the overall structure expands accordingly.

So Tree Monad is basically:

> “Replace each leaf with a whole tree, and keep the branching structure.”


## **Email 741 – Summary**

**Functor**

* Applies `(a -> b)` inside: `f a -> f b`

**Applicative**

* Applies `f (a -> b)` to `f a`

**Monad**

* Sequences computations where the next step returns a wrapped result:
  `m a -> (a -> m b) -> m b`

Monads shine when your function returns a wrapped type already (like Maybe failure, list nondeterminism, tree expansion, state, IO, etc.).


# 🧾 Glossary

**Monad** – A type class for sequencing computations that produce wrapped results.
**Bind (`>>=`)** – “Unwrap then apply”, preventing nested wrappers.
**Monadic function** – A function of type `a -> m b`.
**Flattening** – Avoiding `m (m a)` by collapsing it to `m a`.
**Tree Monad** – Replaces each leaf with a whole tree, recursively.

## 📖 Recommended Reading

[Buy Book](https://www.amazon.com/ProgrammingHaskellGrahamHutton/dp/0521692695)

## 🎓 Final Step: Quiz & Progress Badge

[Start Quiz)](https://coxygen.co/universities/quiz/startquiz.php?id=109)
