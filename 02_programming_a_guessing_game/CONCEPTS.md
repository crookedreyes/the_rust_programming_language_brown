# Chapter 02 · Programming a Guessing Game

[Interactive guide](index.html) · [Rust source](guessing_game/src/main.rs) · [Brown lesson](https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html)

This is the first chapter recorded in this repository. The comparison uses Brown’s [Hello, World!](https://rust-book.cs.brown.edu/ch01-02-hello-world.html) and [Hello, Cargo!](https://rust-book.cs.brown.edu/ch01-03-hello-cargo.html) as the baseline. It describes what the lessons cover. Your own progress may differ.

**What changed?** Earlier programs printed a fixed message. This program reads text, tries to convert it into a number and chooses what to do with the result. The two `match` expressions answer different questions. Did parsing succeed? If it did, how does the guess compare with the secret?

## New

| Concept | Where to look | What you can try or explain |
| --- | --- | --- |
| Paths, modules, `use`, the prelude and traits | Step 1, lines 1–4 | Explain why `io`, `Ordering` and `Rng` are imported, while `String` is already available. |
| Bindings, mutability and scope | Steps 3–4, lines 9–14 | Explain why the secret persists while each pass gets an empty `mut guess`. |
| Associated functions, methods and ranges | Steps 3–4, lines 9 and 14 | Compare `String::new()` with `.gen_range(1..=100)`. Predict what changing the range to `1..100` excludes. |
| Standard input, owned strings and borrowing | Steps 4–5 and 7, lines 14–18 and 27 | Explain why reading needs `&mut guess` while comparing only needs `&secret_number`. |
| Enums, `Result`, patterns and error handling | Steps 5–6, lines 16–23 | Trace a successful read of `abc`. Why does `expect` succeed before `Err(_)` sends you back to the prompt? |
| Text slices, parsing, type annotations, inference and shadowing | Step 6, lines 20–25 | Follow `" 042\n"` through `trim()` and `parse()`. Explain how a second `let` binds a `u32` to the same name. |
| `Ord::cmp`, `Ordering` and exhaustive matching | Steps 7–8, lines 27–34 | Compare 25 with 42 and reverse the operands. Identify which arm runs each time. |
| `loop`, `continue` and `break` | Steps 4, 6 and 8, lines 11–35 | Find the three paths that retry immediately, finish the pass, or end the game. |

## Deepened

| Earlier idea | What changes here | Where to look |
| --- | --- | --- |
| Cargo manages dependencies in a manifest and lockfile. | Add an external crate and use its trait. The manifest requests `rand = "0.8.5"` and the lockfile selects `0.8.8`. | Steps 1 and 3, [Cargo.toml](guessing_game/Cargo.toml) and [Cargo.lock](guessing_game/Cargo.lock) |
| `println!` prints a literal message. | The format string captures the current value of `guess`. Try typing `0042` and predict the digits printed after parsing. | Steps 2 and 6, lines 7 and 25 |

## Review

Brown’s first programs introduced `fn main()`, braces, string literals, macro calls, semicolons and `cargo run`. Find them again in step 2. Which message appears only once, and which appears on every attempt?

## Check your understanding

In the [playground](index.html#playground), keep the secret at 42. Predict the path for each input before trying it.

| Input | Question |
| --- | --- |
| `abc` | Does the comparison run? |
| `101` | Does the range used to generate the secret constrain what the user can enter? |
| ` 042 ` | Which version of the guess is printed, and why does the loop end? |

For later chapters, treat borrowing, traits, enums and shadowing as first encounters here. Revisit the rules behind them when the course explores them in depth.
