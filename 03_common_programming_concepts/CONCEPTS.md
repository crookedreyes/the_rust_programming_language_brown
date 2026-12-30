# Chapter 03 · Common Programming Concepts

[Interactive guide](index.html) · [Shadowing source](shadowing/src/main.rs) · [Array source](invalid_array_element_access/src/main.rs)

Brown’s [chapter introduction](https://rust-book.cs.brown.edu/ch03-00-common-programming-concepts.html), [3.1 Variables and Mutability](https://rust-book.cs.brown.edu/ch03-01-variables-and-mutability.html) and [3.2 Data Types](https://rust-book.cs.brown.edu/ch03-02-data-types.html) through [Invalid Array Element Access](https://rust-book.cs.brown.edu/ch03-02-data-types.html#invalid-array-element-access).

**What can I do now that I couldn’t do in the previous chapter?** I can trace which variable a write changes inside a block, read a tuple of arrays one position at a time, and tell whether an index fails during compilation, parsing or array access.

This in-progress comparison uses [Chapter 02’s record](../02_programming_a_guessing_game/CONCEPTS.md) and its [guessing game](../02_programming_a_guessing_game/guessing_game/src/main.rs). That record uses Brown’s first programs as the Chapter 01 baseline. The categories track coverage, not mastery.

## Examples in the guide

| Steps | Source | What to look for |
| --- | --- | --- |
| 1–4 | [shadowing](shadowing/src/main.rs), lines 1–8 | Brown computes a new value when declaring an inner variable. This program copies the outer value first, then adds two to the copy. |
| 5–7 | Teaching example for 3.1–3.2 | The constant, division, remainder, Boolean and character examples live only in the guide. |
| 8–10 | [invalid_array_element_access](invalid_array_element_access/src/main.rs), lines 1–5 | This file uses two valid fixed indexes. The project name alone doesn’t imply a panic. |
| 11–13 | Teaching example adapted from Brown 3.2 | A five-element array and an index from standard input make runtime failure possible. The guide omits the prompt and prints just the selected value. |

Both projects use Rust edition 2024 and have no external dependencies. The playground’s edits are simulations and leave both source files unchanged.

## New

| Concept | Where to look | Prediction to test |
| --- | --- | --- |
| Typed constants and compile-time expressions | Step 5, `const MINUTES: u32 = 2 * 60;` | Can the compiler use this value outside `main`? What happens if you remove the type? |
| Scalar families, number literals and overflow | Steps 6–7, including the integer sizes detail | Compare `7 / 2` with `7.0 / 2.0`. How would a runtime `u8` of 255 behave if you added one with overflow checks enabled? |
| Remainders, Booleans and characters | Step 7, `7 % 2 == 1` and `'★'` | Change 7 to 8. Which value changes? Would double quotes still give a `char`? |
| Fixed-length tuples, unit and field access | Steps 8–9, `t.0` and `t.1` | Can two fields hold arrays of different lengths? What happens at `t.2`? |
| Fixed-length arrays, repetition and indexing | Steps 8–10, `[3; 4]` and `t.1[0]` | Replace the semicolon with a comma. How does that change the last valid index? |
| Bounds checks and failure timing | Steps 10 and 13 | Compare a fixed `a[2]` with a typed 2 for the same two-element array. The compiler rejects the former by default. The latter compiles and panics at runtime. |

## Deepened

| Earlier idea | What changes here | Where to look |
| --- | --- | --- |
| Chapter 02 steps 3–4 used `mut` for a buffer and braces for scope. | Each binding has its own permission to change. The outer `mut` is unnecessary here. Removing only the inner one makes `+=` fail to compile. | Steps 1–3, shadowing lines 2–5 |
| Chapter 02 step 6 shadowed text with a number. | A second binding can have the same type. Its initializer reads the old binding. The old name becomes visible again when the block closes. | Steps 2–4, shadowing lines 3–7 |
| Chapter 02 step 6 used a `u32` annotation to guide inference. | Unconstrained numbers have defaults. Indexing a single array element uses `usize`. A value may fit that type and still exceed the array’s last index. | Steps 6 and 12–13 |
| Chapter 02 step 6 bound `num` with the pattern `Ok(num)`. | A tuple pattern in `let (a, b) = t;` binds both fields at once. These integer arrays are copied, so `t.1` remains available. | Step 9, array line 3 |
| Chapter 02 steps 5–6 used `expect` for reading and retried a failed parse. | The input example also uses `expect` on parsing. Invalid text stops execution before indexing. | Steps 11–12 |

## Review

- [Chapter 02, steps 1 and 4–5](../02_programming_a_guessing_game/index.html#walkthrough) introduced `use std::io`, `String::new()` and `read_line(&mut …)`. Find the buffer again in step 11.
- [Chapter 02, steps 2 and 6](../02_programming_a_guessing_game/index.html#walkthrough) used `fn main()`, `println!` and captured names. Read `"{x}"` in step 4 and `"{value}"` in step 13.

## Chapter outline

### 3.1 Variables and Mutability
- Variables and Mutability
- Declaring Constants
- Shadowing

### 3.2 Data types
- Scalar Types
- Compound Types

### 3.3 Functions

### 3.4 Comments

### 3.5 Control Flow


Sections 3.3–3.5 are outline entries only. This guide ends at 3.2.

## Check your understanding

Predict each result before using the [playground](index.html#playground).

1. In **Inner binding**, compare the original with **No inner let** and **Immutable inner**. Which version fails before printing anything?
2. Enter `2` for both input experiments. Why can one print a value while the other panics? Then use the same number as a fixed index.
3. For the five-element example, compare `4`, `5` and `abc`. Which input reaches the print, which fails the bounds check and which never reaches the array?
