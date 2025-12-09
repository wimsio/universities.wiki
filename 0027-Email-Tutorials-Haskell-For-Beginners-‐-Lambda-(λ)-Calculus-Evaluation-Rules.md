**Title:** Lambda (λ) calculus evaluation rules (δ, β, α, η conversion/reduction)

**Video:** [https://youtu.be/VS_GK-9xUO4?si=Ebfu8JRGlcn7PKH3](https://youtu.be/VS_GK-9xUO4?si=Ebfu8JRGlcn7PKH3)

## Table of Contents

1. [Why Do We Need Evaluation Rules?](#1-why-do-we-need-evaluation-rules)
2. [Bound vs Free Variables](#2-bound-vs-free-variables)
3. [δ (Delta) Rules – Built-in Operations](#3-δ-delta-rules--built-in-operations)
4. [β (Beta) Reduction – Function Application](#4-β-beta-reduction--function-application)

   * 4.1 [Informal idea](#41-informal-idea)
   * 4.2 [Formal rule](#42-formal-rule)
   * 4.3 [Worked example](#43-worked-example)
5. [α (Alpha) Conversion – Renaming Bound Variables](#5-α-alpha-conversion--renaming-bound-variables)
6. [η (Eta) Conversion – Extensional Equality](#6-η-eta-conversion--extensional-equality)
7. [Putting It Together: How Evaluation Proceeds](#7-putting-it-together-how-evaluation-proceeds)
8. [Summary](#8-summary)
9. [Glossary](#9-glossary)
10. [Multiple Choice Questions (with Answers)](#10-multiple-choice-questions-with-answers)

## 1. Why Do We Need Evaluation Rules?

So far you’ve seen:

* How to **write** lambda terms: `λx. x + 1`, `(λx. x) (λy. y)`
* And how to **apply** them by juxtaposition: `(λx. x + 1) 4`

But that’s just **syntax**.

To *run* a lambda calculus “program” (for example a factorial function), we need **rules** that tell us:

> “Given this expression, what is the next simpler expression, and eventually, what is the result?”

Those rules are the **evaluation / reduction** rules. In this video we focus on:

* Bound vs free variables (needed to state the rules correctly)
* **δ (delta) rules** – for “primitive” operations
* **β (beta) reduction** – for applying lambda abstractions
* **α (alpha) conversion** – for safely renaming bound variables
* **η (eta) conversion** – for expressing when two functions are “the same” by behavior

## 2. Bound vs Free Variables

Consider this lambda expression:

```text
(λx. x + y) 4
```

* The **lambda abstraction** is `λx. x + y`.
* The **argument** applied to it is `4`.

Inside the body `x + y`:

* `x` is introduced (bound) by `λx`.
  It is **bound** in the body.
* There is no `λy` anywhere enclosing `y`, so `y` is **not bound**.
  It is said to occur **free** in the expression.

**Key idea:**

* A variable occurrence is **bound** if it lies inside the scope of a corresponding `λ` with that name.
* A variable occurrence is **free** if there is **no such λ** for it in the expression.

We care about this because:

* **Beta reduction** says “replace occurrences of a parameter with an argument,”
  but we must only replace **free occurrences** of that parameter **in the body**,
  not variables that are **bound by another lambda**.

## 3. δ (Delta) Rules – Built-in Operations

Delta rules handle things like:

```text
4 + 2  →  6
3 * 5  → 15
```

Whenever you encounter a **primitive operation** whose result is known (like integer addition), you can replace it with its evaluated result.

We write this as:

```text
4 + 2   ──δ──▶   6
```

* The arrow `→` (or `⇒`) shows the **direction** of reduction.
* The δ above the arrow labels it as a **delta reduction** (primitive computation).

Conceptually:

> δ-reduction = “Do the built-in arithmetic / primitive operation here.”

Nothing subtle here; the tricky parts come with β, α, and η.

## 4. β (Beta) Reduction – Function Application

### 4.1 Informal idea

Beta reduction is **function application**:

> Apply a lambda abstraction to an argument by **substituting** the argument for the parameter in the body.

Example idea:

```text
(λx. x + 1) 4   →   4 + 1   →δ→   5
```

You can think of beta reduction as:

> Call the function with the argument and then simplify.

### 4.2 Formal rule

A typical formal statement of β-reduction is:

```text
(λx. E) Z   ──β──▶   E[x := Z]
```

Read this as:

> “The application of the lambda abstraction `λx. E` to the argument `Z`
> beta-reduces to the expression `E` where all **free** occurrences of `x` in `E`
> are replaced by `Z`.”

Important details:

* Only **free** occurrences of `x` in `E` are replaced.
* **Bound** occurrences (inside another `λx`) are **not** replaced.
* In full formal treatments, we must be careful to avoid **variable capture** (this is where α-conversion comes in).

### 4.3 Worked example

Take this expression:

```text
(λx. x + 1) 4
```

Break it down:

* Lambda abstraction: `λx. x + 1`

  * Parameter: `x`
  * Body: `x + 1`  (this is `E`)
* Argument: `4`    (this is `Z`)

Step 1 – Identify free occurrences of `x` in `E`:

* The body `x + 1` contains `x` exactly once.
* In the body alone, there is no `λx` around that `x`, so it is **free** in `E`.

Step 2 – Apply β-reduction:

```text
(λx. x + 1) 4   ──β──▶   4 + 1
```

We have taken:

* `E = x + 1`
* Replaced free `x` with `4`, giving `4 + 1`.

Step 3 – Use a δ-rule for arithmetic:

```text
4 + 1   ──δ──▶   5
```

So the full evaluation is:

```text
(λx. x + 1) 4   ──β──▶   4 + 1   ──δ──▶   5
```

That’s exactly the informal “apply function, then do arithmetic” idea, now written with **β** and **δ** labels.


## 5. α (Alpha) Conversion – Renaming Bound Variables

Sometimes in beta reduction, naive substitution can accidentally “capture” variables (change which lambda they are bound to), which is bad.

To avoid this, we use **α-conversion**: renaming bound variables.

Example of α-conversion:

```text
λx. x + 1   ≡α   λz. z + 1
```

Here:

* Both are the **same function**; we just renamed the bound variable from `x` to `z`.
* You must rename **consistently**:

  * Every bound `x` in the body becomes `z`.

Why it matters:

Consider:

```text
(λx. λy. x + y) y
```

If you naïvely substitute the argument `y` into the body without care, you might accidentally mix up the **outer** `y` with the **inner** bound `y`.

To be safe, we can first **alpha-convert**:

```text
(λx. λy. x + y) y
   ≡α
(λx. λz. x + z) y
```

Now beta-reduce:

```text
(λx. λz. x + z) y   ──β──▶   λz. y + z
```

No capture issues: the `y` in the result is now clearly the **argument**, not the inner bound variable.

In general:

> α-conversion lets you rename bound variables to avoid clashes and variable capture during substitution.


## 6. η (Eta) Conversion – Extensional Equality

η-conversion expresses when two functions are “the same” by behavior.

Typical η-rule:

```text
λx. (f x)   ≡η   f
```

provided `x` does **not** occur free in `f`.

Read it as:

> “A function that takes `x` and then applies `f` to `x` is essentially the same as `f` itself.”

Intuitively:

* If for every input `x`, `λx. f x` and `f` return the same result,
* Then they are **extensionally equal** and we can consider them interchangeable.

In Haskell, this is like the difference between:

```haskell
f x = g x
-- which is "eta-equivalent" to
f   = g
```

Eta-conversion is often written with `η` above a step or equality arrow.


## 7. Putting It Together: How Evaluation Proceeds

When evaluating a lambda calculus expression, you typically:

1. **Look for β-redexes** (places where a lambda is applied to an argument):

   * `((λx. E) Z)` →β `E[x := Z]`
2. Inside the body, **use δ-rules** for primitive operations:

   * `4 + 2` →δ `6`
3. Use **α-conversion** when necessary to avoid variable capture:

   * `λx. λy. x + y` ≡α `λx. λz. x + z`
4. Optionally use **η-conversion** to simplify or reason about function equality:

   * `λx. f x` ≡η `f` (if safe to do so).

There are also different **reduction orders** (which redex to reduce first: leftmost, innermost, outermost, etc.), but the core **local rules** are these δ, β, α, and η steps.


## 8. Summary

* We first distinguished **bound** vs **free** variables, which is crucial for substitution.
* **δ (delta) rules** handle **primitive operations** like arithmetic: `4 + 2 → 6`.
* **β (beta) reduction** is the core **function application** rule:

  * `(λx. E) Z → E[x := Z]`.
* **α (alpha) conversion** is safe **renaming of bound variables**, used to avoid capture:

  * `λx. x + 1 ≡ λz. z + 1`.
* **η (eta) conversion** captures the idea of **functions equal by behavior**:

  * `λx. f x ≡ f` when `x` isn’t free in `f`.

Together, these give us a precise way to talk about **how lambda calculus programs run** and how to reason about when two lambda expressions are **equivalent**.


## 9. Glossary

* **Bound variable**
  A variable that is introduced by a lambda, e.g. `x` in `λx. x + y`.

* **Free variable**
  A variable that is *not* bound by any lambda in its scope, e.g. `y` in `λx. x + y`.

* **δ (delta) rule**
  A rule that reduces a **primitive operation** to its result (like arithmetic).

* **β (beta) reduction**
  The rule that applies a lambda abstraction to an argument by substituting the argument for the parameter in the body.

* **Substitution**
  The act of replacing a variable with an expression inside another expression, written `E[x := Z]`.

* **α (alpha) conversion**
  The process of renaming **bound variables** to avoid clashes or variable capture.

* **Variable capture**
  A problem where a free variable accidentally becomes bound because of substitution without renaming.

* **η (eta) conversion**
  A rule that says `λx. f x` is equivalent to `f` when `x` is not free in `f`; formalizes “same behavior” for functions.

* **Redex**
  A *reducible expression*, e.g. `(λx. E) Z` is a β-redex.


## 10. Multiple Choice Questions (with Answers)

Use these to check your understanding of Part 27.


**1.** In the expression `(λx. x + y) 4`, which variables occur **free** in the body `x + y`?

A. Only `x`
B. Only `y`
C. Both `x` and `y`
D. Neither `x` nor `y`

**Answer:** **B**
(Inside the body `x + y`, `x` is bound by `λx`, `y` is not bound anywhere → free.)


**2.** What does a δ (delta) rule do?

A. Renames bound variables
B. Applies a lambda function to an argument
C. Evaluates primitive operations like `4 + 2`
D. Proves two functions are extensionally equal

**Answer:** **C**


**3.** Which of the following is an example of a β-redex?

A. `4 + 2`
B. `λx. x + 1`
C. `(λx. x + 1) 4`
D. `λx. (f x)`

**Answer:** **C**
(A β-redex is a lambda abstraction **applied** to an argument.)


**4.** What is β-reduction, informally?

A. Renaming a bound variable
B. Applying a lambda abstraction to an argument by substituting the argument into the body
C. Removing unused parameters
D. Evaluating integer literals

**Answer:** **B**


**5.** In β-reduction, which occurrences of the parameter are replaced by the argument?

A. All occurrences of that name in the whole program
B. Only bound occurrences
C. Only free occurrences of that name in the **body** of the lambda
D. Only occurrences in primitive operations

**Answer:** **C**


**6.** Which of the following is a valid α-conversion?

A. `λx. x + 1` → `λx. y + 1`
B. `λx. x + 1` → `λz. z + 1`
C. `λx. x + 1` → `λx. x + 2`
D. `λx. x + 1` → `x + 1`

**Answer:** **B**
(We’ve consistently renamed the bound variable `x` to `z`.)


**7.** Why do we sometimes need α-conversion before β-reduction?

A. To shorten the expression
B. To avoid capturing free variables when substituting
C. To increase performance
D. To remove all lambda abstractions

**Answer:** **B**


**8.** Which of the following is an example of η-conversion?

A. `λx. x + 1` → `λy. y + 1`
B. `λx. f x` → `f` (when `x` is not free in `f`)
C. `f` → `λx. f x + 1`
D. `(λx. E) Z` → `E[x := Z]`

**Answer:** **B**


**9.** In the sequence
`(λx. x + 1) 4   ──β──▶   4 + 1   ──δ──▶   5`,
which step uses beta reduction?

A. From `4 + 1` to `5`
B. From `(λx. x + 1) 4` to `4 + 1`
C. Both steps
D. Neither step

**Answer:** **B**


**10.** Which pair of expressions is **α-equivalent** (the same up to renaming bound variables)?

A. `λx. x + y` and `λy. y + y`
B. `λx. x + 1` and `λz. z + 1`
C. `λx. x + 1` and `x + 1`
D. `x` and `λx. x`

**Answer:** **B**

[Quiz and Onchain Progress NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=84)

