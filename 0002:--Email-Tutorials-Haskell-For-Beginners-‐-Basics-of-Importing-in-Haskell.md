[LigerLearn Video 2](https://youtu.be/7tu20mXh9kI?si=G-VUIWMBpDSJtHbJ)

## **📑 Table of Contents**

2.1. Introduction: Why Imports Matter in Haskell
2.2. Modules: How Haskell Organizes Code
2.3. A First Example: Importing the `Int8` Type
2.4. Understanding the `import` Declaration
2.5. Why Imports Must Be at the Top of the File
2.6. Common Mistakes and Error Behavior
2.7. Where to Learn More

---

# **2.1. Introduction: Why Imports Matter in Haskell**

In Haskell, you rarely write an entire program from scratch. Instead, Haskell encourages you to organize functionality into **modules**, each containing definitions, types, and functions that may be shared across different parts of a program. Importing is how you gain access to these external definitions. When writing Haskell code, you will often need features that are not shipped into your script automatically. Import declarations allow you to selectively bring those features into scope, making your scripts more powerful and expressive.

---

# **2.2. Modules: How Haskell Organizes Code**

A **module** in Haskell is a logical container that groups related functionality. Modules may export types, functions, typeclasses, and various other definitions. Other parts of your program can access these exports using the `import` statement. This modular system encourages clear organization and reusability. Instead of having a giant file with everything in it, Haskell lets each module act as a small, well-defined unit. When another file needs something from that unit, an import bridges the connection.

---

# **2.3. A First Example: Importing the `Int8` Type**

To illustrate the basics, consider Haskell’s `Int8` type—an integer type stored in exactly 8 bits. It can represent numbers from **–128 to +127**. Although this type exists in the Haskell ecosystem, it is *not* available in your script automatically. If you try to use it without importing the right module, Haskell will not recognize it.

To make `Int8` available, you must import the module that defines it. The module name is:

```
Data.Int
```

This module exports various fixed-width integer types, including `Int8`. Once imported, you can write code using `Int8` just like any other type.

---

# **2.4. Understanding the `import` Declaration**

A simple import declaration looks like this:

```haskell
import Data.Int
```

When placed at the top of your script, this line instructs the compiler to load everything exported by the `Data.Int` module. In our specific example, the imported module provides access to `Int8`, allowing you to declare variables or functions using that type. Haskell’s import system is flexible, and later in the course you would learn about more advanced importing techniques such as selective imports, qualified imports, or hiding names. For now, this basic import form is enough to begin exploring.

---

# **2.5. Why Imports Must Be at the Top of the File**

Haskell requires all **import declarations to appear before any other code** in your file. This rule ensures that when the compiler processes the rest of the script—particularly function declarations—it already knows which external modules are involved. If imports were allowed to appear anywhere, the compiler would need to re-order or guess how to resolve dependencies, adding unnecessary ambiguity.

Therefore, the correct structure of a Haskell script is:

1. Optional module declaration
2. **All import statements**
3. Function and type definitions

Placing imports lower in the file—after functions or other definitions—will cause Haskell to raise an error. This is one of the first structure rules new learners encounter, and getting it right helps the code remain clean and predictable.

---

# **2.6. Common Mistakes and Error Behavior**

If you accidentally place an import statement after another declaration—such as a function definition—you will receive a compiler error. The error will typically indicate that an `import` is appearing in an unexpected location. This is because Haskell reads the file top to bottom and expects the import phase to be completed before any expressions or definitions appear. Thankfully, fixing the issue is simple: move the import back to the top of the script.

Another common mistake is attempting to use types or functions without importing the necessary module. If this happens, Haskell will report that a name is “not in scope,” reminding you that the required module has not been imported.

---

# **2.7. Where to Learn More**

This lesson is adapted from a short beginner-friendly video clip. The original material invites learners to explore the full video for a broader walkthrough and encourages viewers to continue with the *Introduction to Functional Programming with Haskell* course provided on the Liyar Learn channel. As you move forward, you’ll encounter more sophisticated import patterns and learn how modules are structured internally, giving you deeper control over how your Haskell programs are organized.

---

[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=62)
