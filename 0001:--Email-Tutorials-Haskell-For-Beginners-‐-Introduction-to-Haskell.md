[LigerLearn Video 1](https://youtu.be/Cys_I7TC8Jw?si=U3EMTvtGzJDVYPr4)

## **📑 Table of Contents**

1. **What Is the Haskell Programming Language?**
2. **General-Purpose: Understanding Haskell's Broad Applicability**
3. **Statically Typed: Why Types Matter Before Your Program Runs**
4. **Purely Functional Programming: Immutability and No Side Effects**
5. **Type Inference: Letting the Compiler Think for You**
6. **Lazy Evaluation: Computing Only What You Need**
7. **A Brief History of Haskell: From Academia to Modern Use**
8. **The GHC Compiler: The Engine Behind Your Haskell Code**
9. **Where to Learn More**

# **1. What Is the Haskell Programming Language?**

Haskell is described as a *general-purpose, statically typed, purely functional programming language with type inference and lazy evaluation*. It is named after the logician **Haskell Curry**, whose work influenced functional programming. While this definition may sound dense at first glance, each term communicates a key aspect of how Haskell works and why it is unique. In the sections that follow, we break down this definition into clear, digestible concepts so you understand not just what Haskell is, but why it works the way it does.

# **2. General-Purpose: Understanding Haskell’s Broad Applicability**

Calling Haskell a **general-purpose** language means it is designed to solve problems across a wide range of domains. Unlike domain-specific languages—which are built for narrow tasks such as database querying or web templating—Haskell can be used for systems programming, compilers, financial applications, education, research, blockchain development, and more. Its design does not restrict the programmer to a specific environment or niche. Instead, it encourages exploration and adaptability, allowing you to build software from simple scripts to large, complex systems.

# **3. Statically Typed: Why Types Matter Before Your Program Runs**

Haskell is **statically typed**, meaning that types are checked *at compile time*—before your program ever runs. This provides a significant layer of safety and reliability. If you attempt to use a value in a way that doesn’t match its type, the compiler will catch the mistake early, long before the program executes. This is different from dynamically typed languages where type errors may only surface during execution, sometimes causing late-stage crashes. Haskell’s static typing encourages correctness, clarity, and robust design, all without requiring you to manually annotate every type thanks to powerful inference.

# **4. Purely Functional Programming: Immutability and No Side Effects**

One of Haskell’s most distinctive traits is that it is a **purely functional** language. In this paradigm, *immutability is the default*: once a value is created, it never changes. Instead of modifying data, programs create new values from old ones. Functions in Haskell behave like mathematical functions—calling a function with the same arguments will *always* produce the same result. Because of this, functions do not produce **side effects**, meaning they cannot alter the external world or react unpredictably. This purity makes Haskell code easier to reason about, test, and maintain, especially in larger systems where side effects often lead to complexity and bugs. Later lessons in a full course would explore how Haskell handles real-world effects (like I/O) while preserving purity through special constructs.

# **5. Type Inference: Letting the Compiler Think for You**

Though Haskell is statically typed, the programmer is not always required to explicitly declare the types of variables or functions. Thanks to **type inference**, the compiler is intelligent enough to deduce missing type information in most cases. This keeps code concise and readable while still maintaining the robustness of static type checking. You get the benefits of strong types without the verbosity often associated with statically typed languages. As you write more Haskell code, you will see how natural it feels to let the compiler infer types while allowing you to focus on program logic.

# **6. Lazy Evaluation: Computing Only What You Need**

Haskell uses **lazy evaluation**, meaning that expressions are not computed until their results are truly needed. Instead of evaluating everything eagerly, Haskell delays computation, sometimes indefinitely, if the results are never used. This can greatly improve performance by avoiding unnecessary work. Moreover, lazy evaluation enables elegant programming patterns that would be difficult or impossible in languages where everything is evaluated immediately—such as infinite data structures or complex pipelines where intermediate results need not be fully computed. As with type inference, laziness is a feature you will see in action as you explore more Haskell examples.

# **7. A Brief History of Haskell: From Academia to Modern Use**

Haskell originated not from industry but from **academic research**. In the 1980s, several functional languages were in circulation, with **Miranda** being one of the most widely used. However, Miranda was proprietary software, and this limitation led to the initiative to create an open standard functional language. In 1987, at a conference focused on functional programming and computer architecture, a committee was formed with the goal of unifying functional language design into a freely available standard. Their work culminated in the release of the first version of Haskell in **1990**.

The language evolved steadily, driven by ongoing research, leading to major standard releases such as **Haskell 98** and **Haskell 2010**. These standards provided stability for both teaching and software development, while the language continued to grow through extensions and tooling improvements.

# **8. The GHC Compiler: The Engine Behind Your Haskell Code**

The **Glasgow Haskell Compiler (GHC)** is the dominant and most widely used compiler for Haskell. It serves as the tool that translates your high-level Haskell code into machine-level instructions that a computer can execute. GHC is known for its performance, powerful optimizations, and rich type-system features. It plays a central role in the Haskell ecosystem and is the compiler you would use throughout any practical Haskell course. Its continuous development reflects Haskell’s active research community and commitment to pushing the boundaries of functional programming.

## Glossary of Terms (LigerLearn Video 1)

* **Haskell** — A general-purpose programming language known for strong typing, purity, and laziness.
* **Programming Language** — A formal system for writing instructions that a computer can execute.
* **General-purpose** — Suitable for many kinds of software (not limited to one specific domain).
* **Domain-specific language (DSL)** — A language designed for a narrow task (e.g., SQL for databases).
* **Statically typed** — Types are checked at compile time (before the program runs).
* **Compile time** — The stage when source code is translated and checked before execution.
* **Run time (execution time)** — The stage when the program is actually running.
* **Type** — A category describing what kind of value something is (e.g., number, text).
* **Type checking** — Verifying that values are used consistently with their types.
* **Purely functional** — Programming style where computation is done by functions without side effects.
* **Immutability** — Values do not change once created; “updates” create new values instead.
* **Function (mathematical sense)** — Same inputs always produce the same output.
* **Side effect** — An action beyond returning a value (e.g., printing, reading files, modifying state).
* **I/O (Input/Output)** — Interactions with the outside world (keyboard, screen, files, network).
* **Type inference** — The compiler automatically figures out types without explicit annotations.
* **Type annotation** — Writing the type explicitly in code.
* **Lazy evaluation** — Expressions are evaluated only when their results are needed.
* **Eager (strict) evaluation** — Expressions are evaluated immediately.
* **Infinite data structure** — A concept enabled by laziness where a structure can be unbounded (computed on demand).
* **Compiler** — A program that translates source code into executable form.
* **GHC (Glasgow Haskell Compiler)** — The most widely used compiler for Haskell.
* **Optimization** — Compiler improvements that make code run faster or use fewer resources.
* **Ecosystem** — The surrounding tools, libraries, and community supporting a language.
* **Haskell Curry** — Logician after whom Haskell is named; influenced functional programming ideas.
* **Academic research** — University/research-driven development (as opposed to purely industry-driven).
* **Miranda** — An earlier functional language mentioned as influential and proprietary.
* **Proprietary software** — Software owned and controlled by a vendor; not freely open to modify/distribute.
* **Standard** — A formal specification of a language’s rules and features.
* **Haskell 98** — A major standard release that stabilized the language definition.
* **Haskell 2010** — A later standard revision continuing that stability.
* **Language extensions** — Optional extra features beyond the core standard, often supported by compilers like GHC.


[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=93)
