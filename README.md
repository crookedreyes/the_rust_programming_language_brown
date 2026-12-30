# Learning Rust with Brown’s Interactive Book

I’m working through [Brown University’s interactive edition of *The Rust Programming Language*](https://rust-book.cs.brown.edu/). This repository tracks my progress through the book with Rust exercises, interactive walkthroughs, and notes on how each chapter builds on earlier ideas.

## Chapters

| Chapter | Rust code | Study materials |
| --- | --- | --- |
| [02 · Programming a Guessing Game](https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html) | [main.rs](02_programming_a_guessing_game/guessing_game/src/main.rs) | [Interactive guide](02_programming_a_guessing_game/index.html) · [Concept notes](02_programming_a_guessing_game/CONCEPTS.md) |

## How to use the chapter folders

Each numbered folder contains the chapter’s study materials alongside its Cargo projects.

- **`index.html`** opens offline in a browser. After cloning or downloading the repository, open the file directly to explore the code line by line, try examples in the playground, and take a short quiz.
- **`CONCEPTS.md`** groups ideas into **New**, **Deepened**, and **Review** so you can see what each chapter introduces, expands on, or revisits.
- **Cargo projects** contain the Rust source and dependencies for each exercise. Run Cargo commands from the folder containing `Cargo.toml`.

## Run the guessing game

With Rust and Cargo installed, start from the repository root and run

```sh
cd 02_programming_a_guessing_game/guessing_game
cargo run
```

The game picks a number from 1 to 100. Enter a guess and follow the hints until you find it.

To explore the two `match` expressions, try `abc` and `101`. Which input reaches the comparison with the secret number? Use the guide’s playground to check your prediction.
