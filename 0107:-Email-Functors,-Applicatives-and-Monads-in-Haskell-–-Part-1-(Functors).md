🎥 Video: [Functors Applicatives and Monads in Haskell - Part 1 ](https://youtu.be/xCut-QT2cpI)


## 📚 Table of Contents

1. **Email 700 – What This Series Is About**
2. **Email 701 – Functor as a Type Class**
3. **Email 702 – The Type of `fmap`**
4. **Email 703 – Wrapped vs Unwrapped Values**
5. **Email 704 – Why Normal Function Application Fails on “Wrapped” Values**
6. **Email 705 – What `fmap` Really Does**
7. **Email 706 – Functor Instance Example: Maybe**
8. **Email 707 – Functor Instance Example: List**
9. **Email 708 – Infix Functor Operator `<$>`**
10. **Email 709 – Making Your Own Functor: Tree**
11. **Email 710 – Functor Pattern: Base Case vs Recursive Case**
12. **Email 711 – Summary**
13. **Glossary**
14. **Quiz Questions (Table Format)**
15. **Quiz Options (Table Format)**


## **Email 700 – What This Series Is About**

This is Part 1 of a three-part series on **Functors, Applicatives, and Monads**. In this first part, we focus only on **Functors**.

The main question we want to answer is simple:

> How do we apply a normal function to a value that is “inside” something, like `Just 8` or `[1,2,3]`?

The answer is: **we use a Functor**.


## **Email 701 – Functor as a Type Class**

In Haskell, a **Functor** is a **type class**.

A type class can be thought of like an “interface” in other languages, meaning it describes **what functions a type must provide** if it wants to be considered a Functor.

The Functor type class requires one key function: `fmap`.


## **Email 702 – The Type of `fmap`**

The Functor class looks like this:

```haskell
class Functor f where
  fmap :: (a -> b) -> f a -> f b
```

This type tells a story.

* We start with a normal function: `(a -> b)`
* We also have a value in some context: `f a`
* We want a result still inside the same kind of context: `f b`

So `fmap` is the “safe” way of applying functions inside wrappers.


## **Email 703 – Wrapped vs Unwrapped Values**

The video describes an important beginner idea:

### ✅ Unwrapped value

A plain value like `9` is “unwrapped”.

Example:

```haskell
(+3) 9
```

That works because `9` is directly an `Int`.

### ✅ Wrapped value

A value like `Just 8` is “wrapped”.

Here, the `8` is inside a `Maybe`.

Example:

```haskell
Just 8
```

You cannot apply `(+3)` directly to `Just 8` using normal function application.


## **Email 704 – Why Normal Function Application Fails on Wrapped Values**

This fails:

```haskell
(+3) (Just 8)
```

Because `(+3)` expects an `Int`, but `Just 8` is not an `Int`. It is a `Maybe Int`.

So the real problem is:

> We have a function that works on `a`, but our value is inside `f a`.

We need a way to **push the function into the wrapper**.


## **Email 705 – What `fmap` Really Does**

`fmap` does exactly that.

If you write:

```haskell
fmap (+3) (Just 8)
```

You get:

```haskell
Just 11
```

So the wrapper stays, but the function is applied to the inside.

That is the key Functor idea:

> **A functor lets you apply a function to a value inside a context without removing the context.**


## **Email 706 – Functor Instance Example: Maybe**

Let’s define our own `Maybe2` just like the video:

```haskell
data Maybe2 a = Just2 a | Nothing2
  deriving (Show)
```

Now we make it a Functor:

```haskell
instance Functor Maybe2 where
  fmap f (Just2 a) = Just2 (f a)
  fmap _ Nothing2  = Nothing2
```

The logic is simple:

* If we have `Nothing2`, there is no value inside, so we keep `Nothing2`.
* If we have `Just2 a`, we apply the function to `a` and re-wrap it.

Example:

```haskell
fmap (+3) (Just2 8)   -- Just2 11
fmap (+3) Nothing2    -- Nothing2
```


## **Email 707 – Functor Instance Example: List**

The video points out something important:

For lists, `fmap` is basically the same as `map`.

Example:

```haskell
fmap (+3) [1,2,3]   -- [4,5,6]
map  (+3) [1,2,3]   -- [4,5,6]
```

So anytime you used `map` on lists, you were already using Functor behavior.


## **Email 708 – Infix Functor Operator `<$>`**

Writing `fmap` repeatedly can feel tedious.

Haskell provides an infix operator that means the same thing:

```haskell
(<$>) :: Functor f => (a -> b) -> f a -> f b
(<$>) = fmap
```

So:

```haskell
fmap (+3) (Just 8)
```

is the same as:

```haskell
(+3) <$> (Just 8)
```

This becomes very common in real Haskell code.


## **Email 709 – Making Your Own Functor: Tree**

The video shows a custom tree type:

```haskell
data Tree a
  = Tip a
  | Branch (Tree a) (Tree a)
  deriving (Show)
```

Now we implement Functor:

```haskell
instance Functor Tree where
  fmap f (Tip a) = Tip (f a)
  fmap f (Branch left right) =
    Branch (fmap f left) (fmap f right)
```

This tells us:

* At a `Tip`, apply the function directly.
* At a `Branch`, recurse down both sides.

Example tree:

```haskell
x = Branch (Tip 4) (Branch (Tip 5) (Tip 6))
```

Then:

```haskell
(+3) <$> x
```

becomes:

```haskell
Branch (Tip 7) (Branch (Tip 8) (Tip 9))
```


## **Email 710 – Functor Pattern: Base Case vs Recursive Case**

This is a useful pattern to remember:

* **Base case (holds a real value):** apply the function.
* **Recursive case (holds structure):** rebuild the structure, and recurse with `fmap`.

This same shape comes up again when you learn Applicatives and Monads.


## **Email 711 – Summary**

A Functor answers one big question:

> How do I apply a normal function to a value inside a context?

The rule is:

* You cannot apply functions directly to wrapped values.
* `fmap` (or `<$>`) applies the function **inside** the wrapper and keeps the wrapper.

Functors are the first step toward Applicatives and Monads.


# 🧾 Glossary

**Functor** – A type class for things you can map over.
**Context / Wrapper** – The `f` in `f a`, like `Maybe`, `[]`, `Tree`.
**`fmap`** – Applies a function to the inside value while keeping the wrapper.
**`<$>`** – Infix version of `fmap`.
**Base case** – The constructor that actually holds `a` (like `Tip a` or `Just a`).
**Recursive case** – A constructor that holds sub-structure (like `Branch`).

## 📖 Recommended Reading

[Buy Book](https://www.amazon.com/ProgrammingHaskellGrahamHutton/dp/0521692695)

## 🎓 Final Step: Quiz & Progress Badge

[Start Quiz (Haskell 18 – Functor)](https://coxygen.co/universities/quiz/startquiz.php?id=107)