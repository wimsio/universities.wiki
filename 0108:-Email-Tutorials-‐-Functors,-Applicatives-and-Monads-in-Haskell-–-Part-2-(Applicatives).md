🎥 Video: [Functors, Applicatives and Monads in Haskell – Part 2](https://youtu.be/CNOff5LPKQI)


## 📚 Table of Contents

1. **Email 712 – What Applicatives Add Beyond Functors**
2. **Email 713 – Applicative Is a Type Class**
3. **Email 714 – Applicative Definition (`pure` and `<*>`)**
4. **Email 715 – Intuition: Functor Applies a Normal Function**
5. **Email 716 – Intuition: Applicative Applies a Wrapped Function**
6. **Email 717 – Example: `Just (+1) <*> Just 8`**
7. **Email 718 – Visual Model: “Function is inside the wrapper”**
8. **Email 719 – Building Our Own `Maybe2` Again**
9. **Email 1080 – `Applicative Maybe2` Implementation**
10. **Email 1081 – Why Functor Matters for Applicative**
11. **Email 1082 – Partial Application Trick with `<$>`**
12. **Email 1083 – Example: `(*) <$> Just 8 <*> Just 2`**
13. **Email 1084 – Applicative with Lists**
14. **Email 1085 – Applying Applicatives to Trees**
15. **Email 1086 – `Applicative Tree` Implementation**
16. **Email 1087 – Summary**
17. **Glossary**
18. **Quiz Questions (Table Format)**
19. **Quiz Options (Table Format)**


## **Email 712 – What Applicatives Add Beyond Functors**

A **Functor** solves this problem:

> “How do I apply a normal function `(a -> b)` to a wrapped value `f a`?”

An **Applicative** solves a bigger problem:

> “How do I apply a *wrapped function* `f (a -> b)` to a wrapped value `f a`?”

So Functor lets you map functions over wrapped values.
Applicative lets you **apply wrapped functions** to wrapped values.


## **Email 713 – Applicative Is a Type Class**

Just like Functor, Applicative is a **type class** (think: interface).

If a type wants to be Applicative, it must implement two methods:

* `pure`
* `<*>` (pronounced “apply”)


## **Email 714 – Applicative Definition (`pure` and `<*>`)**

In Haskell, Applicative is defined like this:

```haskell
class Functor f => Applicative f where
  pure  :: a -> f a
  (<*>) :: f (a -> b) -> f a -> f b
```

Key idea:
Applicative requires Functor first (`Functor f => ...`), because Applicatives build on Functors.


## **Email 715 – Intuition: Functor Applies a Normal Function**

Functor case:

```haskell
fmap (+3) (Just 8)
-- Just 11
```

Here `(+3)` is **not wrapped**.
Only the value is wrapped.


## **Email 716 – Intuition: Applicative Applies a Wrapped Function**

Applicative case:

```haskell
Just (+1) <*> Just 8
-- Just 9
```

Here:

* the function `(+1)` is wrapped in `Just`
* the value `8` is wrapped in `Just`
* `<*>` applies them inside the wrapper

So Applicative lets you say:

> “Both the function and the value are inside the same context, and I want the result inside that same context.”


## **Email 717 – Example: `Just (+1) <*> Just 8`**

Let’s read it operationally:

1. Take the function inside the first `Just`: `(+1)`
2. Take the value inside the second `Just`: `8`
3. Apply: `(+1) 8 = 9`
4. Re-wrap the result: `Just 9`

If any side is `Nothing`, the whole thing fails (for Maybe).


## **Email 718 – Visual Model: “Function is inside the wrapper”**

Functor looks like this:

* function is outside
* value is inside

Applicative looks like this:

* function is inside
* value is inside

So Applicative is like:

> Functor + the ability to carry functions in the same context.


## **Email 719 – Building Our Own `Maybe2` Again**

From Part 1 we had:

```haskell
data Maybe2 a = Just2 a | Nothing2
  deriving (Show)
```

And Functor:

```haskell
instance Functor Maybe2 where
  fmap f (Just2 a) = Just2 (f a)
  fmap _ Nothing2  = Nothing2
```

Now we extend it to Applicative.


## **Email 1080 – `Applicative Maybe2` Implementation**

```haskell
instance Applicative Maybe2 where
  pure = Just2

  (Just2 f) <*> mx = fmap f mx
  Nothing2  <*> _  = Nothing2
```

Explanation:

* `pure` is the simplest way to put a value into the context: `Just2 x`.
* If we have a function successfully (`Just2 f`), then applying it to `mx` is just mapping `f` over `mx`.
* If the function side is missing (`Nothing2`), then we cannot apply anything, so the result is `Nothing2`.

Examples:

```haskell
Just2 (+3) <*> Just2 1    -- Just2 4
Nothing2   <*> Just2 1    -- Nothing2
Just2 (+3) <*> Nothing2   -- Nothing2
```


## **Email 1081 – Why Functor Matters for Applicative**

Notice how the implementation reused `fmap`.

That is exactly why Applicative requires Functor:

* Functor handles “apply normal function to wrapped value”
* Applicative adds “unwrap wrapped function first, then fmap it”


## **Email 1082 – Partial Application Trick with `<$>`**

The video shows a nice trick:

If you do:

```haskell
(*) <$> Just 8
```

Then you get:

```haskell
Just ((*) 8)
```

That means we now have a **wrapped function** inside `Just`.

So we can continue with `<*>`:

```haskell
(*) <$> Just 8 <*> Just 2
-- Just 16
```

This is one of the most common real-world applicative patterns.


## **Email 1083 – Example: `(*) <$> Just 8 <*> Just 2`**

Step-by-step:

1. `(*) <$> Just 8` gives `Just ((*) 8)`
2. Now we have a wrapped function `Just ((*) 8)`
3. Apply to `Just 2` using `<*>`
4. Result is `Just (8*2)` = `Just 16`


## **Email 1084 – Applicative with Lists**

Lists are applicative too. The idea is:

* A list of functions can apply to a list of values.
* That produces combinations.

Example:

```haskell
[(+1), (*2)] <*> [1,2,3]
-- [2,3,4,2,4,6]
```

Interpretation:

* apply `(+1)` to all values → `[2,3,4]`
* apply `(*2)` to all values → `[2,4,6]`
* concatenate them

So list applicative is like “try all possible function applications”.


## **Email 1085 – Applying Applicatives to Trees**

The video uses the same `Tree` from Part 1:

```haskell
data Tree a
  = Tip a
  | Branch (Tree a) (Tree a)
  deriving (Show)
```

Functor was:

```haskell
instance Functor Tree where
  fmap f (Tip a) = Tip (f a)
  fmap f (Branch l r) = Branch (fmap f l) (fmap f r)
```

Now Applicative should allow:

* a Tree holding functions
* applied to a Tree holding values
* producing a Tree holding results


## **Email 1086 – `Applicative Tree` Implementation**

The video’s idea is:

* `pure` puts a value in the simplest Tree form → `Tip`
* If the function Tree is a `Tip f`, then it behaves like `fmap f`
* If the function Tree is a `Branch`, recurse on both sides

One simple version matching the video style:

```haskell
instance Applicative Tree where
  pure = Tip

  (Tip f) <*> t = fmap f t
  (Branch lf rf) <*> t =
    Branch (lf <*> t) (rf <*> t)
```

What this means:

* A single function at a tip applies to the whole tree.
* A branching tree of functions applies branch-wise, creating a branching structure of results.

Example:

```haskell
x = Branch (Tip 4) (Branch (Tip 5) (Tip 6))

Tip (*4) <*> x
-- Branch (Tip 16) (Branch (Tip 20) (Tip 24))
```

And if we have multiple function branches:

```haskell
Branch (Tip (+1)) (Tip (*2)) <*> x
-- Branch (Branch (Tip 5) (Branch (Tip 6) (Tip 7)))
--       (Branch (Tip 8) (Branch (Tip 10) (Tip 12)))
```

(You can read this as “the left function tree applied” and “the right function tree applied”.)


## **Email 1087 – Summary**

Applicatives introduce two key powers:

1. **`pure`**: put a normal value into a context.
2. **`<*>`**: apply a wrapped function to a wrapped value.

The main mental shift from Functor → Applicative is:

> Functor: function outside, value inside
> Applicative: function inside, value inside

And the pattern:

```haskell
f <$> fx <*> fy <*> fz
```

is the standard applicative style for combining multiple wrapped inputs.


# 🧾 Glossary

**Applicative** – A type class that allows applying wrapped functions to wrapped values.
**`pure`** – Injects a normal value into the context (`a -> f a`).
**`<*>`** – Applies a wrapped function to a wrapped value (`f (a -> b) -> f a -> f b`).
**Wrapped function** – Something like `Just (+1)` or `Tip (*2)`.
**Partial application** – Applying some arguments now and leaving the rest later, e.g. `(*) 8`.
**Applicative style** – `f <$> x <*> y <*> z`.

## 📖 Recommended Reading

[Buy Book](https://www.amazon.com/ProgrammingHaskellGrahamHutton/dp/0521692695)

## 🎓 Final Step: Quiz & Progress Badge

[Start Quiz (Haskell 18 – Functor)](https://coxygen.co/universities/quiz/startquiz.php?id=108)