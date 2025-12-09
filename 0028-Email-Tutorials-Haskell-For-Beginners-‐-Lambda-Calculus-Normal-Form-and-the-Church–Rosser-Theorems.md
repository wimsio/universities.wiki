**Video:** [https://youtu.be/3xqFPvkL0jE?si=YNfdwUsTiro4ymib](https://youtu.be/3xqFPvkL0jE?si=YNfdwUsTiro4ymib)

## Table of Contents

1. [Normal Form in Lambda Calculus](#1-normal-form-in-lambda-calculus)
2. [Reduction Orders and Examples](#2-reduction-orders-and-examples)

   * 2.1 [Example: arithmetic expression](#21-example-arithmetic-expression)
   * 2.2 [Example: non-terminating (infinite loop)](#22-example-non-terminating-infinite-loop)
   * 2.3 [Example: termination depends on reduction order](#23-example-termination-depends-on-reduction-order)
3. [Lazy vs Eager Evaluation](#3-lazy-vs-eager-evaluation)
4. [Can We Always Know If Normal Form Exists? (Undecidability)](#4-can-we-always-know-if-normal-form-exists-undecidability)
5. [Church–Rosser Theorems](#5-churchrosser-theorems)

   * 5.1 [First Church–Rosser theorem: confluence](#51-first-churchrosser-theorem-confluence)
   * 5.2 [Corollary: uniqueness of normal form](#52-corollary-uniqueness-of-normal-form)
   * 5.3 [Second Church–Rosser theorem: normal-order completeness](#53-second-churchrosser-theorem-normal-order-completeness)
   * 5.4 [Normal-order reduction defined](#54-normal-order-reduction-defined)
6. [How This Relates to Functional Languages (e.g. Haskell)](#6-how-this-relates-to-functional-languages-eg-haskell)
7. [Summary](#7-summary)
8. [Glossary](#8-glossary)
9. [Multiple Choice Questions (with Answers)](#9-multiple-choice-questions-with-answers)

## 1. Normal Form in Lambda Calculus

**Definition (informal):**

> An expression is in **normal form** if it contains **no more reducible expressions** (no more redexes) inside it.

* A **reducible expression** = a place where you can perform a β-reduction, δ-reduction, etc.
* Once there are **no redexes left**, evaluation is **finished**.

So the **evaluation** of a lambda calculus program is:

1. Start with some initial expression `E₀`.
2. Repeatedly apply reduction rules (β, δ, …).
3. If you eventually reach an expression with **no redexes**, that expression is the **normal form** of `E₀`.

If you *never* reach such an expression (you keep reducing forever), then the expression **has no normal form** (it diverges / does not terminate).

## 2. Reduction Orders and Examples

A **reduction order** tells you **which redex to reduce first** when there is more than one choice.

The video walks through:

* A simple numeric example, where **both orders** reach the same result.
* A non-terminating example (infinite loop).
* An example where **one order terminates** and **another does not**.


### 2.1 Example: arithmetic expression

Imagine some arithmetic expression (schematically) with two reducible parts, like:

```text
(56 + 12)
```

But we think of it as being built from smaller reducible pieces, e.g.

* `(7 * 8)` → 56
* `(3 * 4)` → 12

The narrator describes two **reduction orders**:

#### Reduction order 1 (leftmost redex first)

1. Reduce **leftmost** reducible subexpression ⇒ get some intermediate value.
2. Again reduce the next leftmost redex.
3. Continue until you get the final normal form **68**.

#### Reduction order 2 (the other redex first)

1. First reduce the **other** reducible subexpression ⇒ get e.g. 56.
2. Then reduce the remaining one ⇒ 12.
3. Finally combine to reach **68** again.

In this **pure arithmetic** case, both orders end with the **same** result: `68`.

Later, the Church–Rosser theorems will explain why this is expected **when** a normal form exists.


### 2.2 Example: non-terminating (infinite loop)

They then show a lambda term where:

* You perform a β-reduction…
* And the result is **exactly the same** expression again.
* If you repeat, you keep getting the same expression.

This is the classic “diverging” behavior:

```text
E  →β  E  →β  E  →β  ...
```

So:

* There is **always** a reducible expression.
* But you **never** reach a normal form.
* Evaluation **never terminates** → an **infinite loop** in lambda calculus.


### 2.3 Example: termination depends on reduction order

Consider an expression of the form (schematically):

```text
(λx. 3)   Ω
```

Where `Ω` is some diverging (non-terminating) term like the one above.

* The **blue part** in the video is `Ω` (the diverging expression).
* The **black part** is `λx. 3`, which **ignores its argument** and always returns `3`.

Now:

#### If we reduce the blue part first (Ω):

We get:

```text
Ω   →   Ω   →   Ω   → ...
```

So we **never terminate**. The overall expression diverges.

#### If we reduce the black part first:

We beta-reduce:

```text
(λx. 3) Ω   →β   3
```

Since the body is just `3` and **does not use `x` at all**, the argument `Ω` is discarded.
Result `3` has **no redexes**, so it is in **normal form** and evaluation **terminates**.

This example shows:

* Some reduction orders lead to **divergence** (non-termination).
* Other orders lead to a **normal form**, if one exists.

This is closely related to **lazy vs eager evaluation**.


## 3. Lazy vs Eager Evaluation

In the example above:

* The **“black-first”** reduction order ignores the argument `Ω` and reduces the outer function first.

  * This corresponds to a **lazy** strategy: don’t evaluate arguments unless needed.
* The **“blue-first”** reduction order insists on reducing the argument `Ω` first.

  * This corresponds roughly to an **eager** strategy.

The narrator notes:

> This is a kind of lazy evaluation. Lazy evaluation is the default of some languages, like Haskell.

So:

* **Lazy evaluation / normal order** can find a normal form **even when** evaluating the arguments eagerly would **loop forever**.
* Sometimes lazy is better, sometimes eager is fine, but for *termination* guarantees in the lambda calculus, **normal order** is special (see Church–Rosser #2).


## 4. Can We Always Know If Normal Form Exists? (Undecidability)

The video poses a key question:

> Can we know if an expression has a normal form?

For small toy expressions, we can reason about it manually.
But in **general**:

* For arbitrary lambda calculus expressions (equivalently, arbitrary programs),
* It is **undecidable** whether evaluation will terminate / reach normal form.

This is essentially the same phenomenon as the **Halting Problem**:

* There is no algorithm that, for every possible program and input, decides in finite time whether the program will halt.

So:

* We cannot, in general, algorithmically decide if a lambda expression has a normal form.
* We can only *run it* and see, or reason about particular cases.


## 5. Church–Rosser Theorems

There are two Church–Rosser theorems discussed. The proofs are not needed; what matters are the **consequences**.

### 5.1 First Church–Rosser theorem: confluence

The first theorem (informally) says:

> If an expression `E₁` can be reduced to `E₂`,
> then there exists some expression `E` such that
> `E₁` can be reduced to `E`, and `E₂` can also be reduced to that same `E`.

This property is called **confluence**:
different reduction paths can be joined again at some common expression.

You don’t need to memorize the formal statement; the key is the corollary.


### 5.2 Corollary: uniqueness of normal form

From confluence, we get an important corollary:

> If an expression has a **normal form**, then this normal form is **unique**.

So:

* Different reduction orders **cannot** produce **different** normal forms.
* They may take different routes and different numbers of steps,
* But **if** they terminate, they terminate in the **same final result**.

This is exactly why, in the arithmetic example, both reduction orders ended at `68`.


### 5.3 Second Church–Rosser theorem: normal-order completeness

The second theorem concerns **reduction order**:

> If `E₁` reduces to `E₂`, and `E₂` is in normal form,
> then there exists a **normal-order** reduction sequence from `E₁` to `E₂`.

In plain language:

* If **some** reduction strategy eventually reaches a normal form,
* Then **normal-order reduction** (a specific strategy) will **also** reach that same normal form.

Combined with the first theorem, this implies:

* **Normal-order reduction never “misses” a normal form.**
* If a normal form exists, **normal order will find it**.
* If normal order runs forever, then **no strategy** could ever have found a normal form.

At worst, you get **non-termination**, but never a “wrong” normal form.


### 5.4 Normal-order reduction defined

**Normal order** is defined as:

> Always reduce the **leftmost, outermost** reducible expression (redex) first,
> and repeat until no more redexes exist.

* **Leftmost**: reading the expression from left to right, pick the earliest redex.
* **Outermost**: prefer redexes not inside other redexes.

In the earlier example `(λx. 3) Ω`, normal order:

1. Picks the **outermost** redex `(λx. 3) Ω`.
2. Reduces it to `3`, **without touching `Ω`**.
3. Reaches normal form.

That’s exactly the lazy style that allowed us to **avoid** the infinite loop.


## 6. How This Relates to Functional Languages (e.g. Haskell)

* Haskell uses **lazy evaluation** by default, which is closely related to **normal order**.
* The Church–Rosser results give theoretical backing that:

  * If a pure expression has a normal form, lazy evaluation can find it without necessarily evaluating everything.
  * Different evaluation paths won’t lead to **different** final answers, only to termination vs non-termination.

This is one reason why laziness makes sense in a pure functional setting:
you can safely delay computations and still have a well-defined result (if it exists).


## 7. Summary

* An expression with **no reducible subexpressions** is in **normal form**; evaluation is complete.
* Different **reduction orders** can:

  * Sometimes all lead to the same normal form.
  * Sometimes cause divergence (no normal form) if you choose “unlucky” redexes first.
* **Lazy / normal-order evaluation** can terminate in cases where eager evaluation diverges.
* It is **undecidable** in general whether an expression has a normal form.
* **First Church–Rosser theorem (confluence)** ⇒
  If a normal form exists, it is **unique**.
* **Second Church–Rosser theorem** ⇒
  If some reduction sequence reaches a normal form, then **normal-order reduction** will also reach that normal form.
* Normal order = **leftmost, outermost** redex first; this is closely related to lazy evaluation (like in Haskell).


## 8. Glossary

* **Normal form**
  A lambda expression with **no reducible subexpressions** (no redexes). Evaluation is finished.

* **Redex (reducible expression)**
  A subexpression where a reduction rule applies, e.g. a β-redex `(λx. E) Z` or a δ-redex `4 + 2`.

* **Reduction order / strategy**
  A rule for deciding **which redex to reduce next** (e.g. leftmost-outermost).

* **Divergence / non-termination**
  When reduction goes on forever and never reaches a normal form.

* **Lazy evaluation**
  Strategy that delays evaluation of arguments until needed; corresponds to normal-order style.

* **Eager evaluation**
  Strategy that evaluates arguments as early as possible (like most strict languages).

* **Undecidable**
  A property is undecidable if there is **no algorithm** that can always determine it for all inputs (e.g. “does this expression have a normal form?”).

* **Church–Rosser theorem (confluence)**
  Roughly: if an expression can reduce in different ways, there is a way to join those paths again; implies **unique normal form** if one exists.

* **Normal-order reduction**
  Always reduce the **leftmost, outermost** redex first.


## 9. Multiple Choice Questions (with Answers)

Use these to revise Part 28.


**1.** What does it mean for a lambda expression to be in **normal form**?

A. It uses only simple functions
B. It has exactly one lambda abstraction
C. It contains no reducible expressions (no redexes)
D. It has been written in the shortest possible notation

**Answer:** **C**


**2.** What is a **reduction order**?

A. The order functions are defined in a program
B. The order in which redexes are reduced
C. The order in which variables are named
D. The order of parameters in a lambda

**Answer:** **B**


**3.** In the example `(λx. 3) Ω`, where `Ω` diverges, which reduction strategy leads to **termination**?

A. Always reduce `Ω` first
B. Always reduce the outer `(λx. 3) Ω` redex first
C. Reduce both in parallel
D. Neither strategy terminates

**Answer:** **B**


**4.** What does the non-terminating example (where the expression reduces to itself) illustrate?

A. That normal forms are always reachable
B. That some lambda expressions **do not** have a normal form
C. That normal-order reduction always terminates
D. That alpha-conversion is never needed

**Answer:** **B**


**5.** In general, deciding whether an arbitrary lambda calculus expression has a normal form is:

A. Always possible by trying all reduction orders
B. Decidable if we use normal order
C. Undecidable
D. Only possible for arithmetic expressions

**Answer:** **C**


**6.** What is the main corollary of the **first Church–Rosser theorem** (for our purposes)?

A. Expressions always have a normal form
B. Some expressions can have infinitely many normal forms
C. If a normal form exists, it is **unique**
D. Lazy evaluation always terminates

**Answer:** **C**


**7.** What does the **second Church–Rosser theorem** (as presented) tell us about normal-order reduction?

A. Normal order always terminates
B. If some reduction sequence reaches a normal form, normal order will also reach that normal form
C. Normal order gives a different normal form than other orders
D. Normal order never evaluates arguments

**Answer:** **B**


**8.** How is **normal order** reduction defined?

A. Reduce the innermost redex first
B. Reduce the rightmost redex first
C. Reduce the leftmost, outermost redex first
D. Reduce all redexes simultaneously

**Answer:** **C**


**9.** In the arithmetic example where two different reduction orders are tried, what key point is illustrated?

A. Different orders can give different numeric results
B. Different orders may do a different number of steps but reach the same normal form
C. Arithmetic cannot be expressed in lambda calculus
D. Only lazy evaluation can compute arithmetic

**Answer:** **B**

**10.** Why is normal-order (lazy) evaluation particularly interesting in functional languages like Haskell?

A. It ensures the fastest runtime
B. It always prevents infinite loops
C. It can find a normal form even when evaluating arguments eagerly would diverge
D. It is required by the Church–Rosser theorems

**Answer:** **C**

[Quiz and Onchain Progress NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=85)