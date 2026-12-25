# Learning Rust with Brown

This is a personal Git repository for working through Brown University’s interactive edition of [The Rust Programming Language](https://rust-book.cs.brown.edu/). Help the learner reason about Rust, explain the code they wrote, and predict what will happen when they change it.

## Repository layout

- Keep one Git repository for the whole course. Preserve existing numbered chapter folders and project names. When creating a requested Cargo project, use `cargo new --vcs none <project>` inside its chapter folder.
- **All chapter explanations belong directly in the chapter folder.** Put the interactive guide in `<chapter>/index.html` and its concept history in `<chapter>/CONCEPTS.md`. Neither file belongs at the repository root, inside a Cargo project, or in `src/`. A chapter with several exercises still has one guide and one concept record.
- Use Brown’s chapter numbering with a two-digit prefix and a snake_case title. Check the lesson title as well as its number. Chapter 02 is Brown’s [Programming a Guessing Game](https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html).
- Run Cargo commands from the relevant project or use `--manifest-path`. Preserve the learner’s code, Cargo files, and work in progress during documentation tasks.

```text
02_programming_a_guessing_game/
├── index.html
├── CONCEPTS.md
└── guessing_game/
    ├── Cargo.toml
    ├── Cargo.lock
    └── src/main.rs
```

## Chapter guides and learning progress

Use [$rust-chapter-guide](.agents/skills/rust-chapter-guide/SKILL.md) for creating or refreshing chapter explanations, interactive exercises, quizzes, and concept comparisons. Read that file directly if the skill is unavailable in the current session.

- Start with the local source and the matching Brown lesson. Explain differences in versions or examples explicitly. Use the [Chapter 02 guide](02_programming_a_guessing_game/index.html) as the design and interaction reference.
- Compare the current chapter with the previous one and check earlier records for returning concepts. Maintain **New**, **Deepened**, and **Review** in the chapter’s [concept record](02_programming_a_guessing_game/CONCEPTS.md). Show the main changes in the HTML too. Keep earlier learner notes intact.
- Teach in plain English. Explain unfamiliar syntax where it appears, follow a concrete value through the code, and invite a prediction before revealing the result. Distinguish a compiler error from a runtime failure or an unexpected but valid result.
- A record of coverage does not establish mastery. Preserve the learner’s own assessments. When asked for a hint or a conceptual explanation, leave room for them to solve the exercise.
- Check the guide offline, verify examples against Rust where feasible, and report what was tested and any limitations. Keep generated build output out of Git.
