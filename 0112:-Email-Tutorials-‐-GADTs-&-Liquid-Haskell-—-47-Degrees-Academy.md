* 🎥 [GADTs & Liquid Haskell](https://www.youtube.com/live/TPpmmkmUaws?si=RQPeQsbH-E4nDcrv)

## 📚 Table of Contents

1. Email 1 – What “Do More With Your Types” Means
2. Email 2 – Invariants and Why Developers Forget Them
3. Email 3 – Making Implicit Assumptions Explicit
4. Email 4 – Types as Executable Documentation
5. Email 5 – Why Ordinary Types Are Not Enough
6. Email 6 – Introduction to GADTs
7. Email 7 – Type Tags and Constructors
8. Email 8 – Escaped vs Unescaped Strings (GADT Example)
9. Email 9 – Enforcing Correct Usage at Compile Time
10. Email 10 – GADTs as State Machines
11. Email 11 – Why Normal ADTs Fail at State Tracking
12. Email 12 – Data Type Promotion and DataKinds
13. Email 13 – Type Classes Over States
14. Email 14 – Type Families as Type-Level Functions
15. Email 15 – When GADTs Are the Right Tool
16. Email 16 – Introduction to Liquid Haskell
17. Email 17 – Refinement Types and Measures
18. Email 18 – Preconditions and Postconditions
19. Email 19 – Liquid Haskell vs GADTs
20. Email 20 – When to Use Each Tool

## ✉️ Email 1 – What “Do More With Your Types” Means

When we say “do more with your types,” we mean using the type system not only to describe **what kind of data** a function accepts, but also **what properties that data must satisfy**. Instead of relying on comments, conventions, or developer memory, we instruct the compiler to enforce correctness rules automatically.

This approach reduces bugs, increases confidence, and turns types into **active participants** in program correctness.

## ✉️ Email 2 – Invariants and Why Developers Forget Them

An invariant is a rule that must always be true in your program. For example, a list must not be empty, a string must be escaped before rendering, or a connection must be authorized before sending data.

In many codebases, these rules exist only in the developer’s head or in comments. Over time, they are forgotten, violated, or misunderstood. The compiler cannot help enforce what it cannot see.


## ✉️ Email 3 – Making Implicit Assumptions Explicit

Functional programming encourages making assumptions explicit. In Haskell, this already happens when we use `Maybe`, `Either`, or `IO` to describe failure or impurity.

However, we can go further. We can encode assumptions like “this list is non-empty” or “this string is escaped” directly in the type system so that **incorrect programs do not compile at all**.

## ✉️ Email 4 – Types as Executable Documentation

Unlike comments, types are checked by the compiler. When a type says “this function only accepts escaped strings,” that rule is guaranteed to be enforced everywhere.

This transforms types into documentation that **cannot go out of sync** with the code.


## ✉️ Email 5 – Why Ordinary Types Are Not Enough

A normal list type only tells us the type of its elements. It cannot tell us the list’s length, whether it is empty, or whether it contains duplicates.

To track such properties, we need **more expressive types**, and this is where GADTs and Liquid Haskell enter the picture.

## ✉️ Email 6 – Introduction to GADTs

GADTs (Generalized Algebraic Data Types) allow us to attach **extra type-level information** to values. This information is carried by the constructors themselves and refined through pattern matching.

With GADTs, types can describe **structure and state**, not just data shape.


## ✉️ Email 7 – Type Tags and Constructors

In a GADT, constructors specify exactly what type they produce. This allows the compiler to know more precise facts about values depending on how they were constructed.

This is the key difference from ordinary algebraic data types.

## ✉️ Email 8 – Escaped vs Unescaped Strings

A practical GADT example is tracking whether a string has been escaped. We define a tag that represents the escape status, and constructors that enforce whether a string is escaped or not.

Once a function requires an escaped string, the compiler ensures that only properly escaped values can be passed.

## ✉️ Email 9 – Enforcing Correct Usage at Compile Time

With GADTs, we can prevent common security mistakes, such as rendering unescaped user input, by making illegal states unrepresentable.

This means mistakes are caught **before the program ever runs**.

## ✉️ Email 10 – GADTs as State Machines

GADTs are excellent for modeling state machines. For example, a network connection can be in a closed, open, or authorized state.

Each state is represented by a type tag, and transitions are enforced by function types. Invalid transitions simply do not compile.

## ✉️ Email 11 – Why Normal ADTs Fail at State Tracking

With normal ADTs, constructors are polymorphic, meaning users can lie about the state. GADTs prevent this by fixing the state tag at construction time.

This ensures correctness across complex workflows.


## ✉️ Email 12 – Data Type Promotion and DataKinds

Haskell allows value-level constructors to be promoted to the type level using `DataKinds`. This makes it possible to use values like `Open` or `Closed` as types.

This feature is essential for state tracking with GADTs.


## ✉️ Email 13 – Type Classes Over States

Once states become types, we can define type classes that apply only to certain states. For example, sending data may require the connection to be open or authorized.

The compiler enforces these constraints automatically.


## ✉️ Email 14 – Type Families as Type-Level Functions

Type families allow us to compute new types from existing ones. For example, combining two connections may result in a downgraded state.

This enables advanced reasoning at the type level.


## ✉️ Email 15 – When GADTs Are the Right Tool

GADTs are best when modeling **structural properties**, such as protocol states, schemas, or formats.

They are less convenient when properties depend on runtime values.


## ✉️ Email 16 – Introduction to Liquid Haskell

Liquid Haskell extends Haskell with **refinement types**, which attach logical predicates to existing types.

Instead of redefining data structures, we describe constraints using boolean conditions.


## ✉️ Email 17 – Refinement Types and Measures

A refinement type combines a type with a predicate, such as “an integer greater than zero” or “a list with length greater than zero.”

Measures define which properties of data we want to track, such as length or membership.


## ✉️ Email 18 – Preconditions and Postconditions

Refinement types allow us to express preconditions on inputs and postconditions on outputs.

The compiler checks that functions are only called when preconditions are satisfied and that results obey their guarantees.


## ✉️ Email 19 – Liquid Haskell vs GADTs

GADTs encode invariants intrinsically in the type structure. Liquid Haskell encodes them extrinsically as logical constraints.

Liquid Haskell excels at numeric and dynamic properties, while GADTs excel at structural guarantees.


## ✉️ Email 20 – When to Use Each Tool

Use GADTs for state machines, protocols, and schemas. Use Liquid Haskell for numeric bounds, list lengths, and runtime-dependent properties.

Together, they allow you to “do more with your types.”

## 📘 Glossary

**Invariant** – A condition that must always hold true.
**GADT** – A data type whose constructors refine the result type.
**Type Tag** – Extra type information tracking state or structure.
**DataKinds** – A Haskell feature that promotes values to types.
**Type Family** – A function that computes types.
**Refinement Type** – A type combined with a logical predicate.
**Measure** – A tracked property of data used in refinements.
**Precondition** – A condition required before a function call.
**Postcondition** – A condition guaranteed after a function returns.
**SMT Solver** – A tool used to automatically prove logical constraints.

## 🎓 Final Step: Quiz & Progress Badge

[Start Quiz)](https://coxygen.co/universities/quiz/startquiz.php?id=112)