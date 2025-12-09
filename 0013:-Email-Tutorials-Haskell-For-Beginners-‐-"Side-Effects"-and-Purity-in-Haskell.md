[LigerLearn Video 13](https://www.youtube.com/watch?v=_TGop8BFU_4)

## 📑 Table of Contents

* 13.1. What Do “Purity” and “No Side Effects” Mean?
* 13.2. An Impure Function Example (in Python)
* 13.3. Side Effects as Mutations of State
* 13.4. Pure Functions: Same Inputs, Same Outputs
* 13.5. Referential Transparency
* 13.6. Benefits of Purity: Easier Reasoning and Parallelism
* 13.7. Glossary of Terms for This Lesson

## 13.1. What Do “Purity” and “No Side Effects” Mean?

Haskell is often described as a **pure** functional language where values are **immutable by default** and there are **no side effects**. At first, these phrases can sound abstract, so this lesson unpacks what they actually mean in practice. Purity is about how functions behave: given the same inputs, they always produce the same outputs and do not secretly modify anything else in the world. Side effects, on the other hand, are about **changes to state** that happen as a consequence of calling a function.

## 13.2. An Impure Function Example (in Python)

To illustrate impurity, the lesson uses a short example in **Python**. You do not need to know Python to follow the idea. The code does roughly this:

1. Define a global variable `a = 0`.
2. Define a function `add_a_to_arg(x)` that:

   * Declares `a` as global, so it can modify the outer `a`.
   * Updates `a` to `a + 1`.
   * Returns `a + x`.

Now, call `add_a_to_arg(5)` twice:

* On the **first call**, `a` changes from 0 to 1, and the function returns `1 + 5 = 6`.
* On the **second call**, `a` changes from 1 to 2, and the function returns `2 + 5 = 7`.

Even though you passed in the **same argument** `5` both times, the function returned **different results** (6 and 7). This makes it an **impure function**.

## 13.3. Side Effects as Mutations of State

The example also illustrates what is meant by a **side effect**. A side effect is any **mutation of some state** as a result of calling a function. In the Python example:

* Each call to the function **changes** the global variable `a`.
* This change in `a` is a **side effect** of calling the function.

So the function both:

1. Returns a value, and
2. Mutates global state (`a`), which may affect future calls.

Side effects like this make it harder to reason about programs, because you always have to consider not only what the function returns, but also what hidden changes it might be making elsewhere.

## 13.4. Pure Functions: Same Inputs, Same Outputs

In contrast, a **pure function** always returns the **same value** when called with the **same arguments**. It does not read or modify any hidden mutable state. In a pure functional language like Haskell:

* Values are **immutable**: once created, they do not change.
* A function cannot secretly mutate a global variable behind the scenes.

Because there is no mutation, there are no traditional side effects. Calling a pure function is like evaluating a mathematical formula: the output depends only on the inputs, not on some changing global environment.

The lesson notes that Haskell *does* have advanced ways to work with state and mutation when absolutely necessary, but those mechanisms are considered **advanced** and **last resorts**, and they are not part of this beginner’s course.

## 13.5. Referential Transparency

You may also hear the phrase **referentially transparent** used to describe pure functions. Referential transparency means that an expression can be replaced by its **value** without changing the behavior of the program. In other words:

> Given the same inputs, the function always returns the same output.

This is just another way of saying the function is pure. If calling the function could sometimes give a different answer for the same inputs, then you could not safely replace its call with a fixed value, and it would not be referentially transparent.

## 13.6. Benefits of Purity: Easier Reasoning and Parallelism

Purity and referential transparency come with powerful benefits:

1. **Easier reasoning**
   Because functions behave like mathematical functions, you can reason about them more formally. You do not have to track how some hidden state is changing in another part of the program. Everything a function depends on is visible in its arguments.

2. **Safer code structure**
   You don’t have to worry about some shared, mutable global variable being changed unexpectedly by another function. The absence of hidden side effects makes the flow of data and control much clearer.

3. **Simpler parallelism**
   When expressions do not modify shared state, you can evaluate them in **parallel** without worrying about race conditions or inconsistent shared data. Since pure functions cannot interfere with one another via mutable state, running them concurrently becomes much easier.

These properties are a big part of what makes Haskell’s approach to functional programming attractive, even if the concepts take a bit of time to get used to.

## 13.7. Glossary of Terms for This Lesson

* **Pure function**
  A function that always returns the same result for the same arguments and has no side effects (no hidden changes to external state).

* **Impure function**
  A function whose result may depend on or modify external state, so calling it with the same arguments can yield different results.

* **Global variable / global state**
  A variable that exists outside any single function and can be read or modified by multiple parts of a program.

* **Side effect**
  Any observable change in state (such as modifying a variable, writing to a file, updating a database) that occurs as a result of calling a function.

* **Mutation / mutable state**
  Changing the value of a variable after it has been set. In pure functional programming, values are generally immutable.

* **Immutability**
  The property that once a value is created, it cannot be changed. Instead, “updates” create new values.

* **Referential transparency**
  A property of expressions in pure functional languages where an expression can be replaced by its value without changing program behavior. It implies same inputs → same outputs.

* **Parallelism**
  Executing multiple computations at the same time, potentially on different CPU cores. Purity and lack of side effects make this much easier and safer.

* **Functional programming**
  A programming style that treats functions as first-class values and emphasizes pure functions, immutability, and declarative code.

[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=72)
