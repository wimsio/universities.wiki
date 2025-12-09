[LigerLearn Video 15](https://www.youtube.com/watch?v=QZuwUalWR8E)


## 📑 Table of Contents

* 15.1. What an `if` Expression Is in Haskell
* 15.2. Structure of an `if then else` Expression
* 15.3. A Simple Function Example
* 15.4. Rules and Important Notes About `if` in Haskell
* 15.5. Why Haskell Rarely Uses `if` Compared to Other Languages
* 15.6. Glossary of Terms for This Lesson


## 15.1. What an `if` Expression Is in Haskell

In Haskell, conditional logic is expressed using **if expressions**, not if-statements. This distinction is important: in Haskell, `if` is not a control-flow statement that instructs the program to “do something.” Instead, it is an **expression that evaluates to a value**. This means `if` always returns something, and it must return a value of the same type in all branches. You use an `if` expression when you want to choose between two possible results based on a Boolean condition.


## 15.2. Structure of an `if then else` Expression

An `if` expression in Haskell always follows this complete structure:

```
if <Boolean expression> 
then <expression A> 
else <expression B>
```

The logic is straightforward:

* If the Boolean expression evaluates to `True`, the entire `if` expression produces **A**.
* If it evaluates to `False`, it produces **B**.

The key point is that the *entire construct* is an expression, meaning it produces a value just like `3 + 4` or a function call would.


## 15.3. A Simple Function Example

Here is a function that demonstrates this concept clearly. The function takes an integer and returns different strings depending on whether the number is odd or even:

```haskell
greetIfOdd :: Int -> String
greetIfOdd x =
    if odd x
    then "hello"
    else "bye-bye"
```

Explanation:

* The type signature tells us this function takes an `Int` and returns a `String`.
* Inside the function body, we test `odd x`.
* If `odd x` produces `True`, `"hello"` is returned.
* Otherwise, `"bye-bye"` is returned.

The built-in function `odd` checks whether an integer is odd, returning a Boolean.

This small example shows how `if` expressions make logical branching based on conditions both explicit and easy to read.


## 15.4. Rules and Important Notes About `if` in Haskell

Haskell's `if` expression has some rules that differ from conditional constructs in other programming languages:

### **You must include the full `if … then … else` structure.**

Unlike languages such as JavaScript or Python, Haskell **does not allow an `if` without an `else`**. Because `if` is an expression that must evaluate to a value, both branches are required.

### **No need for a `return` keyword.**

In Haskell, the value of the expression following `then` or `else` automatically becomes the value returned by the function. This is because Haskell expressions inherently produce values without needing explicit return statements.

### **No parentheses around the condition.**

Other languages often require something like:

```c
if (x > 3) { ... }
```

Haskell simply writes:

```haskell
if x > 3 then ... else ...
```

This adds to Haskell’s clean, mathematical style.


## 15.5. Why Haskell Rarely Uses `if` Compared to Other Languages

While `if` expressions are useful, Haskell programmers do not use them nearly as often as developers in other languages. Instead, Haskell provides two more powerful mechanisms:

* **Pattern matching**
* **Guards**

These constructs are often clearer, more expressive, and better suited to functional programming. You will learn about both in later modules. For now, the `if` expression is perfectly fine to use for small and simple conditions such as checking whether a number is odd or even.


## 15.6. Glossary of Terms for This Lesson

* **If expression**
  A conditional expression that evaluates to a value based on a Boolean condition. Not a statement—must return a value.

* **Boolean expression**
  Any expression that produces `True` or `False`, such as `odd x` or comparison operators like `x > 10`.

* **Branch**
  One of the possible values produced by an `if` expression: the “then” branch or the “else” branch.

* **Expression**
  A piece of code that evaluates to a value. In Haskell, everything—including `if` logic—is an expression.

* **Return value**
  The value produced by an expression. Haskell does not require a `return` keyword; the final expression in a block is its value.

* **Pattern matching**
  A powerful form of structural decomposition used instead of many traditional `if` expressions. Covered later.

* **Guards**
  A cleaner, declarative way to express conditional logic in function definitions.

* **`odd`**
  A built-in Haskell function that checks whether an integer is odd, returning a `Bool`.


[Quizz & Progress Badge NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=74)
