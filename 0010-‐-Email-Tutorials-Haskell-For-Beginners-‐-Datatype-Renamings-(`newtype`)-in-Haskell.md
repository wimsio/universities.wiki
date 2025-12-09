[LigerLearn Video 10 ](https://www.youtube.com/watch?v=gUHG9H2UAB0&t=7s)

## Table of Contents

1. [Recap: Type Synonyms and Their Limits](#1-recap-type-synonyms-and-their-limits)
2. [What Is a Datatype Renaming?](#2-what-is-a-datatype-renaming)
3. [Introducing `newtype`](#3-introducing-newtype)
4. [Example: `Day`, `Month`, and `Year`](#4-example-day-month-and-year)
   4.1 [Using `newtype` in a Date Tuple](#41-using-newtype-in-a-date-tuple)
   4.2 [How the Compiler Catches Mistakes](#42-how-the-compiler-catches-mistakes)
5. [`type` vs `newtype`: What’s the Difference?](#5-type-vs-newtype-whats-the-difference)
6. [Restrictions and Characteristics of `newtype`](#6-restrictions-and-characteristics-of-newtype)
7. [When Should You Use `newtype`?](#7-when-should-you-use-newtype)
8. [Glossary of Terms](#8-glossary-of-terms)
9. [Quiz 78 – Datatype Renamings (`newtype`) in Haskell](#9-quiz-78--datatype-renamings-newtype-in-haskell)


## 1. Recap: Type Synonyms and Their Limits

Previously you saw how to make Haskell code more readable using **type synonyms**:

```haskell
type Day   = Int
type Month = Int
type Year  = Int

type Date = (Day, Month, Year)
```

This helps **readability**:

* A type like `Date` immediately tells you the meaning of the three `Int`s.
* Names like `Day`, `Month`, and `Year` make type signatures easier to understand.

However, under the hood:

* `Day`, `Month`, and `Year` are *all just* `Int`.
* `Date` is *really* `(Int, Int, Int)`.

So you can still do things like:

```haskell
badDate :: Date
badDate = (31, 31, 2024)  -- day = 31, month = 31 (!)
```

The compiler can’t stop you from mixing up the fields or putting nonsense in there, because everything is still just `Int`. Type synonyms **do not** add type safety; they only rename types for humans.


## 2. What Is a Datatype Renaming?

A **datatype renaming** is:

> A *new* type that has the **same runtime representation** as an existing type,
> but a **different identity** in the type system.

That means:

* It behaves like the original type at runtime (same memory layout).
* But to the **type checker**, it is a *distinct* type.
* So the compiler can catch mistakes like mixing up `Day` and `Month`.

In Haskell, we create a datatype renaming using the `newtype` keyword.


## 3. Introducing `newtype`

The general pattern:

```haskell
newtype NewName = Constructor WrappedType
```

* `newtype` – introduces a new type.
* `NewName` – the **type name**.
* `Constructor` – the **data/value constructor** used to wrap and unwrap values.
* `WrappedType` – the original underlying type (e.g. `Int`, `Text`, `Bool` etc.).

Crucially:

* The new type has **only one constructor**, with **exactly one field**.
* The new type is **distinct** from the wrapped type to the compiler.


## 4. Example: `Day`, `Month`, and `Year`

Here’s the same date model, now using `newtype`:

```haskell
newtype Day   = Day   Int
newtype Month = Month Int
newtype Year  = Year  Int
```

Each line means:

* `Day` is a new type (represented as an `Int`), constructed with `Day`.
* `Month` is a new type (also represented as an `Int`), constructed with `Month`.
* `Year` is a new type (also represented as an `Int`), constructed with `Year`.

Now we can define a date:

```haskell
type Date = (Day, Month, Year)
```

### 4.1 Using `newtype` in a Date Tuple

To build a `Date`, we must call the constructors:

```haskell
myBirthday :: Date
myBirthday = (Day 7, Month 11, Year 1990)
```

Each field is now explicitly tagged:

* `Day 7`
* `Month 11`
* `Year 1990`

This is different from the type-synonym version, where we could just write `(7, 11, 1990)` and hope everyone remembers the order.

### 4.2 How the Compiler Catches Mistakes

Suppose we accidentally swap day and month:

```haskell
wrongDate :: Date
wrongDate = (Month 7, Day 11, Year 1990)
```

The compiler will complain:

* It **expected** a `Day` for the first component but got a `Month`.
* It **expected** a `Month` for the second component but got a `Day`.

With `type` synonyms, this would compile (since everything is `Int`).
With `newtype`, this **fails to compile**, giving you **stronger type safety**.

That’s the key benefit of datatype renamings: **better type safety without changing runtime representation.**


## 5. `type` vs `newtype`: What’s the Difference?

Let’s contrast them directly.

### `type` – Type Synonym

```haskell
type UserId = Int
```

* **No new type** is created.
* `UserId` and `Int` are completely interchangeable.
* Good for **readability only**.
* Compiler **cannot** distinguish `UserId` from `Int`.

### `newtype` – Datatype Renaming

```haskell
newtype UserId = UserId Int
```

* **Creates a new distinct type** `UserId`.
* Has the same underlying representation as `Int`.
* Compiler **does** distinguish `UserId` from `Int`.
* You must use the constructor `UserId` to build values and sometimes to pattern match or unwrap them.

In short:

* Use **`type`** when you just want a nicer name (no extra safety).
* Use **`newtype`** when you want a clearer API *and* stronger type checks.


## 6. Restrictions and Characteristics of `newtype`

`newtype` has some specific rules:

1. **Exactly one constructor**

   ```haskell
   newtype Meter = Meter Double   -- ✅ OK
   ```

   You can’t do:

   ```haskell
   newtype Bad = A Int | B Int    -- ❌ Not allowed
   ```

2. **Exactly one field**

   ```haskell
   newtype Email = Email String        -- ✅ OK
   newtype Bad2  = Bad2 Int String     -- ❌ Not allowed
   ```

3. Because of this shape (one constructor, one field), `newtype` is often described as a **datatype renaming**:

   * It’s essentially a “tag” over an existing type.
   * In the Day/Month/Year example, they’re all “renamings” of `Int`.

4. Performance:

   * Compilers can usually **optimize away** the wrapper at runtime.
   * You get type-safety benefits **without** paying a runtime cost.

5. You’ll often see `newtype` with `deriving`:

   ```haskell
   newtype Day = Day Int
     deriving (Show, Eq, Ord)
   ```

   This asks the compiler to generate standard instances for you
   (you’ll understand this more once you study type classes).


## 7. When Should You Use `newtype`?

Some typical use cases:

* **Different concepts with the same underlying type**

  ```haskell
  newtype UserId     = UserId Int
  newtype ProductId  = ProductId Int
  newtype Quantity   = Quantity Int
  ```

  Now a function that expects a `UserId` cannot accidentally receive a `ProductId`.

* **Improving API clarity**

  Functions become self-documenting:

  ```haskell
  createOrder :: UserId -> ProductId -> Quantity -> IO Order
  ```

  versus:

  ```haskell
  createOrder :: Int -> Int -> Int -> IO Order
  ```

* **Avoiding invalid combinations**

  Like the `Day`/`Month` mix-up case: the compiler helps prevent subtle bugs.

* **Wrapping behavior for type classes**

  Many libraries provide `newtype` wrappers to give a type different instances (e.g. `Sum`, `Product`, `Down`, etc).

For beginners, it’s enough to know:

> If you want to make your types **safer** and more **self-explanatory**,
> and everything would otherwise just be `Int`/`String`/`Double`,
> **reach for `newtype`**.


## 8. Glossary of Terms

**Type synonym (`type`)**
A new *name* for an existing type. No new type is created; purely for readability.

**Datatype renaming**
Another name for a `newtype` that simply wraps an existing type with a new, distinct type identity, but the same runtime representation.

**`newtype`**
A Haskell keyword used to define a new type with exactly one constructor and one field, giving stronger type safety.

**Constructor (data/value constructor)**
The function-like name used to build values of a type.
Example: in `newtype Day = Day Int`, the constructor is `Day`.

**Type constructor**
The name of the type itself (e.g. `Day`, `Month`, `Year`). Used in type signatures. In simple cases, the type constructor and the data constructor share the same name.

**Runtime representation**
How a value is actually laid out in memory. With `newtype`, the representation is the same as the wrapped type.

**Type safety**
The property that the type system prevents invalid combinations of values and catches certain classes of bugs at compile time.


## 9. Quiz 78 – Datatype Renamings (`newtype`) in Haskell

[Quiz and Onchain Progress NFT](https://coxygen.co/universities/quiz/start-quiz.php?id=78)
