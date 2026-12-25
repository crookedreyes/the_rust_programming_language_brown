# Adapting the interactive guide

Use [the guessing game](../../../../02_programming_a_guessing_game/index.html) as the live template. Read it before editing. For a new guide, work from a copy in the target chapter. For an existing guide, edit in place and retain the learner's additions. Keep the template itself intact when working on another chapter.

## Preserve the recognizable layout

- Reuse the inline styles, responsive breakpoints, book icon, Rust Notes header, two-digit chapter label, pixel crab, title and short section subtitles. Retain the three navigation destinations in order, including their URL fragments.
- **Walkthrough** pairs a dark, numbered source viewer with a white explanation panel. Keep the selectable lines, copying, progress segments, step menu, previous and next controls, example choices and expandable questions. On small screens stack the code above the explanation.
- **Playground** pairs editable inputs or code choices with a visible trace. Use the chapter's actual problem. For example, a mutability lesson could switch between assignment, shadowing and a mutable binding, then show the compiler's decision and resulting value. Label browser simulations and state what they omit. A compile error has no runtime output.
- **Quick quiz** gives explanations for both outcomes, a review link to the relevant step, a final score and a restart. Ask learners to predict code behavior and explain mistakes. Include a question that connects to an earlier chapter when appropriate.
- Keep the expandable “What’s new” summary under the walkthrough with links to specific steps, the local concept record and the matching Brown lesson. Use relative paths for local files. Inline the resources needed for the guide itself so double-clicking the HTML works offline.

## Replace all chapter-specific behavior

| Location in Chapter 02 | Adaptation |
| --- | --- |
| Page title, heading, header, section labels, subtitles and footer | Replace chapter identity, counts, links and paths. Check filenames, command examples, accessibility labels and quiz completion text. |
| `#source`, `highlight`, `codeRows` | Embed the exact displayed Rust file. Preserve whitespace and handle special text such as a literal closing script tag safely. Adjust token highlighting to the new syntax. Replace the guessing game's hard-coded click choices for lines 2, 4 and 22. |
| `lessons` and `showLesson` | Each lesson has a title, inclusive one-based line range, intro and expandable detail pair. Optional choices associate a button label with a concrete result and an explanation. Cover every nonempty line exactly once, including closing braces. Adapt the final step's action label. |
| `.concepts` | Summarize New, Deepened and Review from this chapter's record. Here `data-step` starts at 1 and `data-option` starts at 0. Recheck links after reordering steps. |
| `#playground`, `traceTurn`, event listeners and initialization | Replace the game form, sample inputs, parsing, trace, feedback, review targets and startup call together. Keep invalid states recoverable. Use text nodes for user input. |
| `questions`, `showQuestion`, `review` | Each question holds the prompt, alternatives, correct answer index, explanation and lesson index. Both indices start at 0. Review should preserve the quiz state. |

For a chapter with multiple files, keep the file name, copied text, line ranges and review links synchronized with the selected example. Remove leftover game logic and wording except for intentional comparisons to Chapter 02.

## Verify before handoff

1. Check folder placement and relative links. Compare the concept record and HTML with earlier coverage. Confirm each topic points to an actual example, or identify it as course-only.
2. Compare each embedded file with the local source. Check Rust examples from the relevant project using `cargo check --locked` when a lockfile is present. Test intentional compilation errors or variants in a temporary copy. For interactive commands provide finite input that reaches an exit or use a timeout.
3. Open the page locally at desktop and phone widths. Check the console, wrapping, keyboard controls, copy action, step menu, line selections, example choices and concept links. Verify first and last steps and switching between sections.
4. Check a normal case, a boundary and a mistake against Rust where feasible. Test quiz feedback for right and wrong answers, review links, score and reset. Report any checks that could not run.
