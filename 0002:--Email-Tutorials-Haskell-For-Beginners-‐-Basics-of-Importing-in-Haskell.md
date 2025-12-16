[LigerLearn Video 2](https://youtu.be/7tu20mXh9kI?si=G-VUIWMBpDSJtHbJ)

## **📑 Table of Contents**

* 2.1. Introduction: Why Imports Matter in Haskell
* 2.2. Modules: How Haskell Organizes Code
* 2.3. A First Example: Importing the `Int8` Type
* 2.4. Understanding the `import` Declaration
* 2.5. Why Imports Must Be at the Top of the File
* 2.6. Common Mistakes and Error Behavior
* 2.7. Where to Learn More

# **2.1. Introduction: Why Imports Matter in Haskell**

In Haskell, you rarely write an entire program from scratch. Instead, Haskell encourages you to organize functionality into **modules**, each containing definitions, types, and functions that may be shared across different parts of a program. Importing is how you gain access to these external definitions. When writing Haskell code, you will often need features that are not shipped into your script automatically. Import declarations allow you to selectively bring those features into scope, making your scripts more powerful and expressive.


# **2.2. Modules: How Haskell Organizes Code**

A **module** in Haskell is a logical container that groups related functionality. Modules may export types, functions, typeclasses, and various other definitions. Other parts of your program can access these exports using the `import` statement. This modular system encourages clear organization and reusability. Instead of having a giant file with everything in it, Haskell lets each module act as a small, well-defined unit. When another file needs something from that unit, an import bridges the connection.

# **2.3. A First Example: Importing the `Int8` Type**

To illustrate the basics, consider Haskell’s `Int8` type—an integer type stored in exactly 8 bits. It can represent numbers from **–128 to +127**. Although this type exists in the Haskell ecosystem, it is *not* available in your script automatically. If you try to use it without importing the right module, Haskell will not recognize it.

To make `Int8` available, you must import the module that defines it. The module name is:

```
Data.Int
```

This module exports various fixed-width integer types, including `Int8`. Once imported, you can write code using `Int8` just like any other type.

# **2.4. Understanding the `import` Declaration**

A simple import declaration looks like this:

```haskell
import Data.Int
```
When placed at the top of your script, this line instructs the compiler to load everything exported by the `Data.Int` module. In our specific example, the imported module provides access to `Int8`, allowing you to declare variables or functions using that type. Haskell’s import system is flexible, and later in the course you would learn about more advanced importing techniques such as selective imports, qualified imports, or hiding names. For now, this basic import form is enough to begin exploring.


# **2.5. Why Imports Must Be at the Top of the File**

Haskell requires all **import declarations to appear before any other code** in your file. This rule ensures that when the compiler processes the rest of the script—particularly function declarations—it already knows which external modules are involved. If imports were allowed to appear anywhere, the compiler would need to re-order or guess how to resolve dependencies, adding unnecessary ambiguity.

Therefore, the correct structure of a Haskell script is:

1. Optional module declaration
2. **All import statements**
3. Function and type definitions

Placing imports lower in the file—after functions or other definitions—will cause Haskell to raise an error. This is one of the first structure rules new learners encounter, and getting it right helps the code remain clean and predictable.

# **2.6. Common Mistakes and Error Behavior**

If you accidentally place an import statement after another declaration—such as a function definition—you will receive a compiler error. The error will typically indicate that an `import` is appearing in an unexpected location. This is because Haskell reads the file top to bottom and expects the import phase to be completed before any expressions or definitions appear. Thankfully, fixing the issue is simple: move the import back to the top of the script.

Another common mistake is attempting to use types or functions without importing the necessary module. If this happens, Haskell will report that a name is “not in scope,” reminding you that the required module has not been imported.

## Glossary of Terms (LigerLearn Video 2)

* **Import (import declaration)** — A statement that brings definitions from another module into scope (e.g., `import Data.Int`).
* **Imports “in scope”** — Imported names become available for use in the current file.
* **Scope** — The region of code where a name (type/function/value) is visible and usable.
* **Not in scope** — A compiler error meaning a name isn’t available (often because you forgot an import).
* **Module** — A named container that groups related Haskell code (types, functions, typeclasses, etc.).
* **Module export** — A definition a module makes available for other modules/files to use.
* **Module system** — The overall mechanism Haskell uses to organize code into modules and connect them via imports.
* **Reusability** — Writing code once (in a module) so it can be used across many files/projects.
* **Organization (code structure)** — Splitting a program into smaller, clearer units (modules/files).
* **Data.Int** — A standard Haskell module that provides fixed-width integer types like `Int8`.
* **Int8** — A signed 8-bit integer type (typically ranges from **-128 to +127**).
* **Fixed-width integer** — An integer type with a specific number of bits (8, 16, 32, 64…).
* **8 bits** — The storage size for `Int8` (a “byte”).
* **Compiler** — A program (like GHC) that checks and translates Haskell code.
* **Top of file rule** — Haskell requires imports to appear before other definitions/expressions in a source file.
* **Module declaration** — An optional header that names the current file’s module (usually placed before imports).
* **Dependency** — External code your file relies on (brought in via imports).
* **Selective import** — Importing only specific names from a module (more precise than importing everything).
* **Qualified import** — Importing a module under a prefix so names are referenced with that prefix.
* **Hiding names** — Importing a module while excluding certain exported names.
* **Common mistake (imports placement)** — Putting an `import` after a function/type definition, causing a compiler error.
* **Unexpected location error** — A compiler error that occurs when `import` appears where it’s not allowed.


[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=62)
