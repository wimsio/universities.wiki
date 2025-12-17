[AFP 8 – Monads II: Maybe, List and State – Graham Hutton](https://youtu.be/9injd7JE6vU?si=iBpVxpQrTrbV0eX3)


## 📚 Table of Contents

1. **Email 800 – Recap: What We Discovered Last Time**
2. **Email 801 – Bind as Sequencing with Failure**
3. **Email 802 – The Formal Definition of a Monad**
4. **Email 803 – The Role of `return` in the Monad Class**
5. **Email 804 – Category Theory and Design Motivation**
6. **Email 805 – Example 1: The `Maybe` Monad Revisited**
7. **Email 806 – Why `Maybe` Supports `do` Notation**
8. **Email 807 – Example 2: Making Lists Monadic**
9. **Email 808 – Understanding List Bind Conceptually**
10. **Email 809 – Defining Bind for Lists**
11. **Email 810 – Lists as Nondeterministic Computations**
12. **Email 811 – Example: Generating Pairs with the List Monad**
13. **Email 812 – List Monads vs List Comprehensions**
14. **Email 813 – Why Monads Generalize List Comprehensions**
15. **Email 814 – Example 3: Why We Need the State Monad**
16. **Email 815 – What Is a State Transformer?**
17. **Email 816 – Adding Result Values to State**
18. **Email 817 – Visualizing State Transformers**
19. **Email 818 – Currying and Extra Inputs**
20. **Email 819 – Turning State Transformers into a Data Type**
21. **Email 820 – Removing the Wrapper: The `app` Function**
22. **Email 821 – Making State Transformers Monadic**
23. **Email 822 – Defining `return` for the State Monad**
24. **Email 823 – Intuition Behind State `return`**
25. **Email 824 – Defining Bind for the State Monad**
26. **Email 825 – State Threading Explained**
27. **Email 826 – Why the State Monad Matters**
28. **Glossary**
29. **Quiz Questions (Table Format)**
30. **Quiz Options (Table Format)**
31. **Next Steps**
32. **Quiz & Progress Badge**


## **Email 800 – Recap: What We Discovered Last Time**

In the previous lecture, we did not begin by defining monads directly. Instead, we **discovered** them by solving a practical programming problem. We wanted to evaluate expressions safely, avoiding runtime crashes such as division by zero.

By observing repeated patterns of failure handling using the `Maybe` type, we identified a common sequencing pattern. That pattern was abstracted into the **bind operator**, written as `(>>=)`.

This discovery showed us that monads are fundamentally about **sequencing computations whose results may influence later steps**.


## **Email 801 – Bind as Sequencing with Failure**

The bind operator for `Maybe` has the following type:

```haskell
(>>=) :: Maybe a -> (a -> Maybe b) -> Maybe b
```

This type precisely captures the idea of sequencing computations that may fail. First, we perform a computation that may return `Nothing` or `Just a`. If it fails, the entire computation fails. If it succeeds, the result is passed to the next step.

Importantly, **failure propagation happens automatically**. The programmer does not need to write explicit checks at every step.


## **Email 802 – The Formal Definition of a Monad**

Now that we understand the intuition, we can give the **formal Haskell definition** of a monad:

```haskell
class Applicative m => Monad m where
  (>>=)  :: m a -> (a -> m b) -> m b
  return :: a -> m a
```

This definition tells us that a monad is an applicative functor that additionally supports a sequencing operation via `(>>=)`.

The requirement that `Monad` extends `Applicative` ensures that monads build on earlier abstractions rather than replacing them.


## **Email 803 – The Role of `return` in the Monad Class**

The function `return` allows us to inject a plain value into a monadic context:

```haskell
return :: a -> m a
```

At first glance, `return` looks exactly like `pure`. In fact, by default:

```haskell
return = pure
```

The reason `return` exists separately is partly historical and partly due to its roots in category theory. In practice, it serves as a conventional way to introduce values when writing monadic code.


## **Email 804 – Category Theory and Design Motivation**

Monads originate in **category theory**, a mathematical framework for studying abstract structure. Functors, applicatives, and monads all have precise mathematical definitions.

Haskell adopts these ideas not for mathematical elegance alone, but because they turn out to be extremely useful for structuring real programs. The design allows us to reason about effects while preserving purity.


## **Email 805 – Example 1: The `Maybe` Monad Revisited**

We now formally declare `Maybe` as a monad:

```haskell
instance Monad Maybe where
  Nothing >>= _ = Nothing
  Just x  >>= f = f x
```

This definition exactly matches our earlier intuition. A failed computation propagates failure, while a successful computation passes its value forward.

We rely on the default definition of `return`, which behaves the same as `pure`.


## **Email 806 – Why `Maybe` Supports `do` Notation**

Because `Maybe` is an instance of `Monad`, we automatically gain access to `do` notation. This notation is simply syntactic sugar for repeated uses of `(>>=)`.

As a result, we can write programs that look imperative while remaining purely functional.


## **Email 807 – Example 2: Making Lists Monadic**

Lists already support mapping and applicative application. To make them monads, we only need to define `(>>=)`:

```haskell
instance Monad [] where
  xs >>= f = concat (map f xs)
```

This definition says: apply `f` to every element of the list, producing lists of results, and then flatten them into a single list.


## **Email 808 – Understanding List Bind Conceptually**

The list monad represents **nondeterministic computation**. Each element of the list represents a possible value. Binding corresponds to exploring all possible paths and collecting their results.

This interpretation makes lists surprisingly powerful when used with `do` notation.


## **Email 809 – Defining Bind for Lists (Alternative View)**

The same definition can be written using list comprehensions:

```haskell
xs >>= f = [ y | x <- xs, y <- f x ]
```

This version highlights the close relationship between list monads and list comprehensions.


## **Email 810 – Lists as Nondeterministic Computations**

When using the list monad, a computation succeeds multiple times, once for each possible result. Sequencing corresponds to combining choices from multiple sources.

This idea is central to search problems, combinatorics, and logic programming.


## **Email 811 – Example: Generating Pairs with the List Monad**

Using `do` notation, we can generate all pairs from two lists:

```haskell
pairs :: [a] -> [b] -> [(a,b)]
pairs xs ys = do
  x <- xs
  y <- ys
  return (x, y)
```

This code systematically explores all combinations of elements from both lists.


## **Email 812 – List Monads vs List Comprehensions**

The same function can be written as a list comprehension:

```haskell
pairs xs ys = [ (x,y) | x <- xs, y <- ys ]
```

While both are equivalent, list comprehensions are limited to lists. `do` notation works for **any monad**.


## **Email 813 – Why Monads Generalize List Comprehensions**

Monads capture the essence of sequencing with context. List comprehensions are just one specific instance of this idea. Monads allow us to reuse the same mental model for failure, nondeterminism, state, and more.


## **Email 814 – Example 3: Why We Need the State Monad**

Many programs manipulate **state**, meaning values that evolve over time. In imperative languages, state is handled via mutation. In Haskell, we must model state explicitly and purely.

This motivates the **state monad**.


## **Email 815 – What Is a State Transformer?**

A basic state transformer is a function:

```haskell
State -> State
```

However, most computations also produce a result value.


## **Email 816 – Adding Result Values to State**

We refine the type to:

```haskell
State -> (a, State)
```

This means: given a state, produce a result and a new state.


## **Email 817 – Visualizing State Transformers**

A state transformer can be visualized as a box that consumes a state and produces both a value and an updated state. These diagrams make it easier to reason about state flow.


## **Email 818 – Currying and Extra Inputs**

Thanks to currying, state transformers can accept additional inputs without changing their fundamental structure. This allows us to write flexible and reusable stateful computations.


## **Email 819 – Turning State Transformers into a Data Type**

To make state transformers instances of typeclasses, we define:

```haskell
newtype ST a = S (State -> (a, State))
```

Using `newtype` ensures zero runtime overhead.


## **Email 820 – Removing the Wrapper: The `app` Function**

We define an application function:

```haskell
app :: ST a -> State -> (a, State)
app (S f) s = f s
```

This simply unwraps the transformer.


## **Email 821 – Making State Transformers Monadic**

To complete the monad instance, we define `return` and `(>>=)` for `ST`.


## **Email 822 – Defining `return` for the State Monad**

```haskell
return x = S (\s -> (x, s))
```

This creates a computation that returns a value without changing the state.


## **Email 823 – Intuition Behind State `return`**

State `return` does nothing except pass the state through unchanged. It is the identity computation in the state world.


## **Email 824 – Defining Bind for the State Monad**

```haskell
st >>= f =
  S (\s ->
    let (x, s') = app st s
    in app (f x) s'
  )
```

This definition threads state through sequential computations.


## **Email 825 – State Threading Explained**

The output state of one computation becomes the input state of the next. This threading is explicit, predictable, and purely functional.


## **Email 826 – Why the State Monad Matters**

The state monad allows us to:

* write clear, sequential-looking programs,
* avoid mutation,
* reason formally about behavior.

It underpins interpreters, compilers, and even I/O.


## 🧾 Glossary

**Monad** – an abstraction for sequencing computations with context.
**Bind (`>>=`)** – sequences computations and propagates effects.
**`Maybe` monad** – models failure.
**List monad** – models nondeterminism.
**State monad** – models stateful computation in a pure way.
**State transformer** – a function from state to result and new state.


## 📖 Recommended Reading

[Buy Book](https://www.amazon.com/ProgrammingHaskellGrahamHutton/dp/0521692695)

## 🎓 Final Step: Quiz & Progress Badge

[Start Quiz (Haskell 18 – Functor)](https://coxygen.co/universities/quiz/startquiz.php?id=105)