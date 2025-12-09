[LigerLearn Video 21](https://www.youtube.com/watch/Za37vDCw1sk)

## 📑 **Table of Contents**

* 21.1. Why Whitespace Matters in Haskell
* 21.2. A Common Beginner Error: Misaligned Code
* 21.3. Understanding Whitespace Errors
* 21.4. Practical Whitespace Guidelines
* 21.5. Why Haskell Enforces Whitespace Rules
* 21.6. Glossary of Terms
* 21.7. Quiz

## **21.1. Why Whitespace Matters in Haskell**

One of the first things every Haskell beginner must learn is that **whitespace is significant**. This may surprise you depending on your background:

* If you come from **Python**, where indentation also matters, this will feel familiar.
* But if you come from languages like **C, Java, or JavaScript**, where whitespace mostly doesn’t matter, Haskell’s strictness may feel odd at first.

Haskell uses whitespace for **layout**, meaning indentation determines how code groups together. This impacts how the compiler parses—and understands—your code.

## **21.2. A Common Beginner Error: Misaligned Code**

Consider this broken example:

```haskell
a :: Int
   a = 10
```

The type signature and the value binding **do not start at the same column**. When you try to compile this, Haskell gives an extremely confusing error:

```
Illegal type signature in: type signatures are only allowed in patterns with scoped type variables.
```

A beginner would never guess this has anything to do with whitespace.
But the fix is simple:

```haskell
a :: Int
a = 10
```

Now the code compiles perfectly.


## **21.3. Understanding Whitespace Errors**

Sometimes Haskell gives clearer messages like:

```
parse error
```

This usually means:

* Lines are misaligned
* Indentation breaks expected layout
* Tabs are mixed with spaces
* A block (like `where`) is not indented correctly

At this stage of learning, Haskell’s layout rules can feel mysterious because you haven't yet learned all constructs that rely on them—like `where`, `let`, `do`, `case`, and others. As the course continues, each construct will reveal **how indentation defines scope**.

But for now, the takeaway is:

> If an error looks completely nonsensical, **suspect whitespace first**.


## **21.4. Practical Whitespace Guidelines**

As a beginner, follow these rules carefully:

### ✔ **Always use spaces, NEVER tabs**

Tabs cause misalignment that isn’t visible but breaks parsing.

### ✔ **Align declarations at the same indentation level**

Example:

Correct:

```haskell
x :: Int
x = 5
```

Incorrect:

```haskell
x :: Int
  x = 5
```

### ✔ **Follow indentation shown in examples**

When learning, copy examples *exactly*, character for character.

### ✔ **Indent blocks consistently**

You will learn constructs like:

* `where` blocks
* `let … in …` expressions
* `case` expressions
* `do` notation

Each requires indentation rules, and you’ll meet them gradually.

### ✔ **Start each top-level line at the same column**

This keeps your code valid until you learn exception cases.


## **21.5. Why Haskell Enforces Whitespace Rules**

Even though whitespace rules seem demanding at first, they have benefits:

* They eliminate the need for braces `{}` and semicolons `;`
* They enforce visually clean, structured code
* They make complex logic easier to read once you understand the patterns
* They align the code you see with how it is parsed internally

This consistency will begin to feel natural as you progress.

## **21.6. Glossary of Terms**

* **Whitespace**
  Spaces, tabs, and line breaks used to visually format code.

* **Indentation**
  The number of spaces before a line. In Haskell, indentation often defines structure.

* **Layout rule**
  Haskell’s mechanism for interpreting indentation as code grouping.

* **Parse error**
  An error meaning Haskell couldn’t understand the structure of your code—usually due to whitespace.

* **Alignment**
  Ensuring related lines begin at the same column so the compiler treats them as part of the same block.

## 🎓 **Quiz**

[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=81)


