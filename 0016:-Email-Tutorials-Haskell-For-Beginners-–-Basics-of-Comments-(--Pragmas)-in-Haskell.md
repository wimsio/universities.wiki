[LigerLearn Video 16](https://www.youtube.com/watch?v=S1r42eHKg7k)


## 📑 Table of Contents

* 16.1. Why Comments Matter in Haskell
* 16.2. Line Comments with `--`
* 16.3. Nested (Block) Comments with `{-` and `-}`
* 16.4. Compiler Pragmas Inside Special Block Comments
* 16.5. Documentation Comments for Tools (e.g. `-- |`)
* 16.6. When and How You’ll Use These Comment Types
* 16.7. Glossary of Terms for This Lesson


## 16.1. Why Comments Matter in Haskell

Comments in Haskell serve the same high-level purpose as in any other language: they allow you to add **explanations, notes, and metadata** to your code that are ignored by the compiler. Good comments help future readers—including future you—understand the *why* behind the code, not just the *what*. In Haskell, comments also have some special forms that are used for **compiler directives** (pragmas) and for **documentation generation tools**, so it’s worth knowing the basic styles from the beginning.


## 16.2. Line Comments with `--`

The first and simplest type of comment in Haskell is the **line comment**.

* A line comment starts with **two consecutive dashes**:

  ```haskell
  -- this is a line comment
  ```
* Everything after `--` on that line is treated as a comment and is **ignored by the compiler**.
* The comment ends automatically at the **end of the line**.

Line comments are ideal for short explanations, quick notes, or temporarily disabling a single line of code. You’ll see these used very frequently in real Haskell code.

Example:

```haskell
x :: Int
x = 42  -- this is the answer to life, the universe, and everything
```

Here, the code still compiles as normal; the comment is there purely for humans.


## 16.3. Nested (Block) Comments with `{-` and `-}`

The second major type is the **nested comment**, also called a **block comment**.

* A block comment starts with:

  ```haskell
  {-
  ```
* And ends with:

  ```haskell
  -}
  ```
* Everything between `{-` and `-}` is treated as a comment and **ignored by the compiler**.

Block comments are especially useful when you want to comment out a **larger section** of code or text, possibly spanning multiple lines.

Example:

```haskell
{-
This is a block comment.
You can write multiple lines here.
The compiler will ignore all of it.
-}
```

These comments are called *nested* because, unlike in some languages, you can nest them inside each other correctly as long as the `{ -` / `- }` pairs are properly matched. This can be handy when temporarily commenting out code that already contains block comments.


## 16.4. Compiler Pragmas Inside Special Block Comments

There is a special kind of block comment used for **compiler pragmas**. Pragmas are **extra hints or instructions** given to the compiler to control certain behaviors or enable certain language features.

A pragma has this form:

```haskell
{-# ... #-} 
```

Notice that it looks like a block comment `{- -}` with **hash symbols** added inside at the start and end.

Example from the lesson:

```haskell
{-# LANGUAGE Haskell2010 #-}
```

This particular pragma tells the compiler to treat the file according to the **Haskell 2010 language standard**. Some important details:

* **Some pragmas must appear in specific places**.
  For example, `LANGUAGE` pragmas (like the one above) must appear at the **top of the file**, before any regular code.
* Other pragmas are more flexible and may appear in different positions within the file, depending on their purpose.

Although pragmas look like special comments, the compiler pays attention to what is written inside them, unlike ordinary comments.


## 16.5. Documentation Comments for Tools (e.g. `-- |`)

Another comment style you’ll see in Haskell code is used specifically for **documentation generation**. One common form looks like this:

```haskell
-- | This function squares a number.
square x = x * x
```

Here:

* The comment starts with `--` followed by a **space and a pipe** (`-- |`).
* The text after `-- |` is intended to be the **main description** for the function that follows.
* Documentation tools (like Haddock) use this style to extract nicely formatted documentation from your source code.

You don’t need to fully understand the function definition syntax yet; what matters here is recognizing this pattern as a **documentation comment** rather than a normal line comment. There are also additional documentation styles, but for now it’s enough to know that `-- |` comments are meant to be read by doc tools as the primary description of definitions such as functions, types, or modules.


## 16.6. When and How You’ll Use These Comment Types

In this beginner phase, you will mostly use:

* **Line comments (`--`)**
  For quick explanations, notes, and small clarifications.

* **Block comments (`{-` … `-}`)**
  When you want to temporarily comment out a region of code, or write longer explanations across multiple lines.

You might run into:

* **Pragmas (`{-# ... #-}`)**
  At the top of Haskell files, especially in more advanced projects or when enabling extra language features.

* **Documentation comments (`-- |`)**
  In libraries or codebases that are documented for others, and later when you start documenting your own functions.

For now, you do not need to use every style extensively. Knowing **what they are** and **what they look like** will already make it easier to read real-world Haskell code and understand why certain lines are ignored by the compiler or interpreted as special instructions.


## 16.7. Glossary of Terms for This Lesson

* **Line comment (`--`)**
  A comment that starts with two dashes and continues to the end of the line. Ignored by the compiler.

* **Block comment / nested comment (`{- ... -}`)**
  A multi-line comment delimited by `{-` and `-}`. Everything in between is ignored by the compiler and can span several lines.

* **Nested comment**
  A block comment that can contain other block comments inside it, as long as the opening and closing markers are properly matched.

* **Pragma (`{-# ... #-}`)**
  A special kind of compiler directive written inside a pragma-style block comment. Used to give the compiler extra instructions (e.g. language standards, optimizations, extensions).

* **`LANGUAGE` pragma**
  A specific pragma used to enable language standards or extensions. Must appear near the top of the file before code.

* **Documentation comment (`-- |`)**
  A line comment style intended for documentation tools. The text after `-- |` describes the following function, type, or definition.

* **Documentation-generation tools**
  Tools that read source code and documentation comments to produce human-readable reference documentation (for example, HTML docs).

* **Compiler**
  The program that translates your Haskell source code into an executable program. It ignores comments (except pragmas) and uses the rest to build your program.


[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=75)
