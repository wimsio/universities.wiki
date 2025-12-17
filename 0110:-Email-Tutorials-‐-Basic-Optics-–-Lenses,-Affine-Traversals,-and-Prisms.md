[Basic Optics – Lenses, Affine Traversals, and Prisms](https://youtu.be/geV8F59q48E?si=wrDmyHkWBLOCFcru)

## 📚 Table of Contents

1. **Part 800 – What Are Optics?**
2. **Part 801 – Why Optics Exist**
3. **Part 802 – Lenses: Getters and Setters Combined**
4. **Part 803 – Viewing, Setting, and Updating with Lenses**
5. **Part 804 – Lenses Are First-Class Values**
6. **Part 805 – Lens Composition**
7. **Part 806 – Optics-Based Interfaces**
8. **Part 807 – The Problem with Missing Fields**
9. **Part 808 – Affine Traversals**
10. **Part 809 – Composing Lenses into Affine Traversals**
11. **Part 810 – Prisms**
12. **Part 811 – Why Prisms Matter**
13. **Part 812 – The Hierarchy of Optics**
14. **Part 813 – Summary**
15. **Glossary**
16. **Next Steps**

## **Part 800 – What Are Optics?**

When we talk about *optics* in functional programming, we mean a **composable way to access and modify parts of a value**.

An optic is not the value itself.
It is a **description of how to focus on part of a value**.

For example, given a `Person`, an optic may describe how to reach the person’s name.
Another optic may describe how to reach the first name inside the name.

The key idea is that **optics compose**.
By composing small optics, we can build powerful and precise ways to access deeply nested data.

## **Part 801 – Why Optics Exist**

In many languages, accessing nested data is easy, but *updating* nested data is painful.

In Haskell, updating nested records often requires rebuilding the entire structure by hand.
This leads to boilerplate, repetition, and fragile code.

Optics solve this problem by giving us:

* precise access to parts of data
* composable updates
* type-safe guarantees
* reusable abstractions

They let us write code that feels **direct**, **declarative**, and **local**, even when data is deeply nested.


## **Part 802 – Lenses: Getters and Setters Combined**

The most basic optic is a **lens**.

A lens represents something that:

1. **always exists**
2. can be **viewed**
3. can be **updated**

Conceptually, a lens is just a **getter and a setter bundled together**.

If you have a lens focusing on a person’s name:

* you can *get* the name
* you can *replace* the name
* you can *modify* the name using a function

This should feel familiar if you have used fields or properties in other languages.

## **Part 803 – Viewing, Setting, and Updating with Lenses**

A lens supports three fundamental operations:

* **view** – retrieve the focused value
* **set** – replace the focused value
* **over** – apply a function to the focused value

For example, instead of:

1. getting the name
2. modifying it
3. setting it back manually

You can say:

> “Using the `name` lens, apply this function to the name.”

This makes code shorter, clearer, and less error-prone.

## **Part 804 – Lenses Are First-Class Values**

A crucial difference between lenses and ordinary fields is that **lenses are values**.

Because lenses are values:

* you can store them in variables
* you can pass them to functions
* you can return them from functions
* you can compose them

This is what makes optics powerful in functional programming.
They are *data* that describes how to work with other data.


## **Part 805 – Lens Composition**

Lens composition is the heart of the optics idea.

If you have:

* a lens from `Person` to `Name`
* a lens from `Name` to `String` (first name)

You can compose them into:

* a lens from `Person` to `String`

The important point is this:

> You compose the lenses **first**, and then apply them to the value.

This is the opposite of object-oriented property access, where you apply access step by step.


## **Part 806 – Optics-Based Interfaces**

Instead of exposing record fields, you can expose **only optics**.

This gives you major advantages:

* You can change the internal data structure without breaking users.
* You can create **virtual fields** that do not exist physically.
* You can enforce invariants through controlled access.
* You avoid fragile pattern matching across the codebase.

An optics-based interface is more flexible and more stable over time.


## **Part 807 – The Problem with Missing Fields**

Not all data can be safely accessed with a lens.

A lens **promises** that the focused value always exists.

But consider a type like:

```haskell
User = Person | Entity
```

A `Person` has an age.
An `Entity` does not.

So “age” cannot be a lens, because the value may not exist.

This is where lenses stop being sufficient.


## **Part 808 – Affine Traversals**

An **affine traversal** is like a lens, but weaker.

It represents a focus that may exist **zero or one time**.

An affine traversal supports:

* **preview** – try to get the value (may fail)
* **set** – replace the value *if it exists*
* **over** – modify the value *if it exists*

If the focus is not present, the operation does nothing.

Affine traversals are perfect for optional data.


## **Part 809 – Composing Lenses into Affine Traversals**

When you compose optics, the result becomes **as weak as necessary**.

If you compose:

* a lens
* with an affine traversal

The result is an affine traversal.

This reflects reality:
if any part of the path may fail, the whole path may fail.

Optics composition preserves correctness by construction.


## **Part 810 – Prisms**

A **prism** focuses on a specific constructor of a sum type.

For example:

* “User is a Person”
* “Event is UserAdded”
* “JSON value is an Object”

Prisms are like affine traversals, but they add one extra ability:

> They can **build** the whole value from the focused part.

This makes prisms feel like **first-class constructors**.


## **Part 811 – Why Prisms Matter**

Prisms let you:

* safely inspect sum types
* update only when the constructor matches
* build values when you only have the payload

They replace pattern matching with composable, reusable logic.

They also integrate seamlessly with lenses and traversals.


## **Part 812 – The Hierarchy of Optics**

Optics form a hierarchy:

* **Lens** – exactly one value
* **Affine Traversal** – zero or one value
* **Prism** – affine traversal + builder
* **Traversal** – zero or more values
* **Isomorphism** – reversible mapping

When you compose optics, you move *up* the hierarchy as needed.

This hierarchy is enforced by the type system.


## **Part 813 – Summary**

Optics give us:

* composable access to data
* safe updates without boilerplate
* expressive manipulation of complex structures
* a uniform way to work with products, sums, and collections

They turn data access into a **first-class, typed abstraction**.


# 🧾 Glossary

**Optic** – A composable description of how to access part of a value
**Lens** – Focuses on exactly one value
**Affine Traversal** – Focuses on zero or one value
**Prism** – Focuses on one constructor of a sum type and can build it
**Traversal** – Focuses on zero or more values
**Composition** – Combining optics into more powerful optics

### Quiz: Basic Optics in Haskell (20 Multiple-Choice Questions)

#### 1) What is the simplest beginner-friendly description of an optic?

A. A value that stores data inside it
B. A composable description of how to focus on part of a value
C. A kind of mutable pointer used for record fields
D. A special syntax rule for pattern matching

#### 2) What main problem do optics solve in Haskell?

A. They make recursion unnecessary
B. They allow mutation of immutable records
C. They reduce boilerplate when reading and updating nested data
D. They replace the type system with runtime checks

#### 3) Why is updating nested records in Haskell often “painful” without optics?

A. Because Haskell does not support records
B. Because you must rebuild outer layers after changing inner parts
C. Because you must write loops for every update
D. Because Haskell values cannot be copied

#### 4) When is a **lens** the correct optic to use?

A. When a value might be missing
B. When you want to focus on exactly one value that always exists
C. When you want to focus on many values in a list
D. When the data has multiple constructors and you want one constructor

#### 5) Why is “age” not a lens for `User = PersonUser Person | EntityUser String`?

A. Because lenses cannot target integers
B. Because `EntityUser` has no age, so the focus is not guaranteed
C. Because sum types cannot use optics
D. Because prisms must be used for all records

#### 6) What does `view` do (conceptually)?

A. It replaces a focused value
B. It extracts the focused value (assuming it always exists)
C. It applies a function to every element in a list
D. It builds a larger value from a smaller one

#### 7) What does `set` do (conceptually)?

A. It applies a function to a focused value
B. It tries to read a value that might not exist
C. It replaces the focused value with a new one
D. It converts a sum type into a product type

#### 8) What does `over` do (conceptually)?

A. It removes a field from a record
B. It updates the focused value by applying a function, then stores it back
C. It always returns `Nothing` if the value is missing
D. It converts a lens into a prism

#### 9) Why are lenses described as “first-class values”?

A. Because they are stored in memory like integers
B. Because they can be passed around, stored, returned, and composed
C. Because they are built into the compiler
D. Because they only work with “classy” records

#### 10) What is the key advantage of optic **composition**?

A. It allows two unrelated types to become equal
B. It lets you build a deeper focus path from small optics
C. It automatically generates record types
D. It removes the need for `Maybe`

#### 11) What happens when you compose a lens with an optic that can fail?

A. The result becomes unsafe and crashes at runtime
B. The result becomes as weak as necessary and can also fail
C. The result stays a lens because lenses are always stronger
D. The result becomes an isomorphism automatically

#### 12) What is an **affine traversal**?

A. An optic that focuses on exactly one value always
B. An optic that focuses on zero or one value
C. An optic that focuses on exactly two values
D. An optic that focuses on infinitely many values

#### 13) Why does an affine traversal use `preview` instead of `view`?

A. Because `view` is only for lists
B. Because `preview` can return `Maybe` when the value might not exist
C. Because `preview` is faster than `view`
D. Because `view` only works for integers

#### 14) What does `preview` return?

A. Always a plain value
B. A `Maybe` value: `Just x` if found, otherwise `Nothing`
C. A list of all possible focused values
D. A function waiting for more inputs

#### 15) What is a **prism** mainly used for?

A. Focusing on record fields that always exist
B. Focusing on one constructor of a sum type
C. Focusing on every element in a list
D. Making recursion faster

#### 16) How is a prism different from an affine traversal?

A. A prism cannot fail, but an affine traversal can
B. A prism can also build the larger value from the focused part
C. A prism only works for lists
D. A prism returns a tuple instead of `Maybe`

#### 17) In beginner terms, what does it mean that prisms are “first-class constructors”?

A. They let you mutate constructors
B. They can build a full sum-type value from a constructor payload
C. They remove constructors from your code
D. They turn constructors into type classes

#### 18) Which optic would you typically use to focus on “many values” (like all elements of a list)?

A. Lens
B. Prism
C. Traversal
D. Isomorphism

#### 19) What is an **isomorphism** in optics?

A. A mapping that can only go in one direction
B. A reversible conversion between equivalent representations
C. A way to select one constructor only
D. A way to focus on zero or one value only

#### 20) What is the best beginner mental model for optics?

A. Optics are a special form of mutable reference
B. Optics are reusable “paths” into data that you can compose
C. Optics are just record fields with different syntax
D. Optics are only useful for advanced category theory

Here are the **answers with clear beginner-friendly explanations**, so a new Haskell learner understands *why* each answer is correct.


## ✅ Answer Key – Basic Optics in Haskell


### **1) What is the simplest beginner-friendly description of an optic?**

**Correct answer: B**

An optic is not data itself. It is a *description of how to focus on part of a value*, and that description can be reused and composed.


### **2) What main problem do optics solve in Haskell?**

**Correct answer: C**

Optics reduce the boilerplate required to read and update deeply nested immutable data structures, which otherwise require rebuilding everything manually.


### **3) Why is updating nested records in Haskell often “painful” without optics?**

**Correct answer: B**

Because Haskell values are immutable, changing an inner field requires reconstructing all surrounding layers by hand.


### **4) When is a lens the correct optic to use?**

**Correct answer: B**

A lens is used when the focused value *always exists* and there is exactly one such value.


### **5) Why is “age” not a lens for `User = PersonUser Person | EntityUser String`?**

**Correct answer: B**

Because `EntityUser` has no age, the value may not exist, and lenses require the value to always be present.


### **6) What does `view` do (conceptually)?**

**Correct answer: B**

`view` extracts the focused value, assuming the optic guarantees that the value exists.


### **7) What does `set` do (conceptually)?**

**Correct answer: C**

`set` replaces the focused value with a new value inside the larger structure.


### **8) What does `over` do (conceptually)?**

**Correct answer: B**

`over` applies a function to the focused value and then stores the updated result back into the structure.


### **9) Why are lenses described as “first-class values”?**

**Correct answer: B**

Lenses can be passed as arguments, stored in variables, returned from functions, and composed—just like any other value.


### **10) What is the key advantage of optic composition?**

**Correct answer: B**

Small optics can be combined to form a path into deeply nested data without rewriting access logic.


### **11) What happens when you compose a lens with an optic that can fail?**

**Correct answer: B**

The result becomes an optic that can fail, because the whole path may fail if any part of it can fail.


### **12) What is an affine traversal?**

**Correct answer: B**

An affine traversal focuses on *zero or one* value, making it suitable for optional or constructor-specific data.


### **13) Why does an affine traversal use `preview` instead of `view`?**

**Correct answer: B**

Because the value might not exist, `preview` safely returns a `Maybe` instead of assuming success.


### **14) What does `preview` return?**

**Correct answer: B**

It returns `Just value` if the focus exists, or `Nothing` if it does not.


### **15) What is a prism mainly used for?**

**Correct answer: B**

Prisms focus on a specific constructor of a sum type, such as one case of an `Either` or a custom algebraic data type.


### **16) How is a prism different from an affine traversal?**

**Correct answer: B**

A prism can *also build* the larger value from the focused part, not just inspect or update it.


### **17) In beginner terms, what does it mean that prisms are “first-class constructors”?**

**Correct answer: B**

Given the constructor’s payload, a prism can construct the entire sum-type value.


### **18) Which optic would you typically use to focus on “many values”?**

**Correct answer: C**

Traversals are used when there may be zero, one, or many focused values, such as elements in a list.


### **19) What is an isomorphism in optics?**

**Correct answer: B**

An isomorphism represents a reversible conversion between two equivalent representations of data.


### **20) What is the best beginner mental model for optics?**

**Correct answer: B**

## 📖 Recommended Reading

[Buy Book](https://www.amazon.com/ProgrammingHaskellGrahamHutton/dp/0521692695)

## 🎓 Final Step: Quiz & Progress Badge

[Start Quiz)](https://coxygen.co/universities/quiz/startquiz.php?id=110)



