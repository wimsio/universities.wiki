[LigerLearn Video 12](https://www.youtube.com/watch/eD_zsp1Sfbg)

## 📑 Table of Contents

* 12.1. Why Do We Declare Types?
* 12.2. What Is Type Checking?
* 12.3. A Simple Type Mismatch Example
* 12.4. Type Safety and Preventing Whole Classes of Errors
* 12.5. Haskell’s Reputation: “Difficult” Because It’s Strongly Typed
* 12.6. No Implicit Casts and Conversions
* 12.7. Learning to Read and Appreciate Type Errors
* 12.8. Glossary of Terms for This Lesson

## 12.1. Why Do We Declare Types?

At the simplest level, the purpose of **types** is to **constrain the values** a variable can take to a valid set. When you say a variable is of type `Int`, you are promising that only integer-like values will ever live there. Types act as a contract between different parts of your program, making it clear what kind of data is expected and what is not allowed. This constraint is not just documentation: in Haskell, it is automatically enforced by the compiler.

## 12.2. What Is Type Checking?

The process of verifying and enforcing the type constraints in your program is called **type checking**. In Haskell, type checking happens at **compile time**, before your program ever runs. The compiler looks at the code, the type signatures, and all inferred types, and ensures that every use of a value is consistent with its type. Only if everything checks out will the compiler allow your program to be compiled into an executable. If there are any mismatches, compilation stops with a type error.

## 12.3. A Simple Type Mismatch Example

Consider an example where you declare a variable `a` to be of type `Integer`, and then try to bind it to a **character** value, such as `'5'`. The compiler will report a **type mismatch**:

* It **expected** an `Integer` (because of the declared type).
* It **actually got** a value of type `Char`.

Because of this mismatch, the program will **not compile at all** until you fix the problem, for example by giving `a` a real numeric value or changing the declared type. This may feel strict, but it prevents you from accidentally mixing incompatible data, like numbers and characters, in ways that would cause confusing bugs at runtime.

## 12.4. Type Safety and Preventing Whole Classes of Errors

By performing type checking before your code runs, the compiler ensures that your program is **type safe**. Type safety means that operations are only applied to values for which they actually make sense. This removes the possibility of a whole **class of type-related runtime errors**—for example, trying to add a number to a string or indexing a list with something that is not a number. Expressions that successfully pass type checking are said to be **well formed** or **well typed**. Once your program is well typed, you know that certain categories of bugs cannot happen when the program runs.

## 12.5. Haskell’s Reputation: “Difficult” Because It’s Strongly Typed

Haskell has a stereotype of being **difficult** for beginners. A major reason for this perception is that new learners often encounter **many type errors** while they are getting used to the language. Compared to many other languages, Haskell is more **strongly typed**: it is much stricter about how types can be used, and it refuses to silently “help” by converting between types behind your back.

Beginners may write code that would compile in other languages, but in Haskell the compiler stops them with a type error. This can feel frustrating at first, but it is a direct result of the language giving you stronger guarantees about correctness.

## 12.6. No Implicit Casts and Conversions

In many mainstream languages, the compiler or runtime will perform **implicit conversions** (also called **casts**) for you, such as automatically turning an integer into a floating-point number or even a string in some contexts. Haskell is much more conservative about this. It does not quietly change types in the background, because doing so can hide mistakes.

Instead, if you need a conversion, you must do it **explicitly**, using dedicated functions. As a beginner, this can feel like extra work, and the compiler may seem unhelpful or strict. Over time, however, you learn that this discipline keeps your code clear and reduces subtle bugs, since every place where types change is visible in the source.


## 12.7. Learning to Read and Appreciate Type Errors

The lesson encourages you not to fear or get angry at type error messages. Instead, treat them as guidance from a smart assistant whose job is to catch mistakes **before** your program runs. When the compiler reports a type error:

* It is telling you **where** something does not line up.
* It often tells you **what it expected** and **what it actually found**.

As you gain experience, you become better at reading these messages and quickly understanding what needs to change. The key mindset shift is this: be glad the error is being caught at **compile time** rather than causing a confusing failure at **runtime**. In the long run, these strict checks lead to code that is more robust, reliable, and easier to maintain.

## 12.8. Glossary of Terms for This Lesson

* **Type**
  A classification that constrains which values a variable or expression may hold and how it can be used (e.g. `Int`, `Char`, `Bool`).

* **Type checking**
  The compile-time process of verifying that all expressions and operations in a program obey their declared or inferred types.

* **Type mismatch**
  An error that occurs when the compiler expects one type but finds a different one, such as expecting `Int` but getting `Char`.

* **Type safety**
  A property of a language or program where operations are only performed on compatible types, preventing type-related runtime errors.

* **Well-typed / well-formed expression**
  An expression that successfully passes type checking and obeys all type rules of the language.

* **Strongly typed**
  A language characteristic where type rules are enforced strictly and the compiler does not silently ignore or auto-correct type errors.

* **Implicit conversion / cast**
  A type conversion performed automatically by the compiler or runtime without being explicitly written in the code. Haskell generally avoids these.

* **Compile time**
  The phase when the compiler analyzes and translates source code into an executable, before the program begins running.

* **Runtime**
  The phase when the compiled program is actually executing and manipulating values in memory.

[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=71)
