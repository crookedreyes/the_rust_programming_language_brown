---
name: rust-chapter-guide
description: Build or refresh offline interactive chapter guides for Brown’s Rust book using this repository’s Chapter 02 design. Use for chapter walkthroughs, playgrounds, quizzes, concept records, or comparisons with earlier chapters. Leave ordinary Rust debugging and short Q&A in chat unless documentation is requested.
---

# Rust chapter guide

Read the repository's `AGENTS.md`. Work in the numbered chapter directory. The full guide consists of `index.html` and `CONCEPTS.md` directly alongside the exercise directories. For a comparison requested in chat, use the records to answer without creating a guide. For a targeted edit, preserve unrelated content.

## Identify the lesson

1. Match the number and title against [Brown's interactive book](https://rust-book.cs.brown.edu/). Use the specific lesson URL in the guide. Check the chapter's existing notes, all relevant Rust files, manifests, edition and locked dependencies. Ignore build artifacts.
2. Base code explanations on the learner's actual revision. If it differs from the book, explain the effect without silently changing the exercise. If there is no local code, label a small original teaching example clearly. For several exercises, use a selector or named examples inside the same chapter page.
3. Read the preceding chapter's record and scan older chapter records in numerical order. Compare by meaning, including concepts previously encountered under different syntax. For missing chapters use the relevant Brown sections as a stated baseline. If unavailable, mark the comparison provisional and name the gap. Never infer that missing files imply mastery or lack of exposure.

## Track what changed

Follow the [Chapter 02 concept record](../../../02_programming_a_guessing_game/CONCEPTS.md). Begin with the chapter, source links, comparison baseline and a short answer to “What can I do now that I couldn't do in the previous chapter?”

| Category | Decision | Include |
| --- | --- | --- |
| New | First meaningful encounter in the material covered so far | The concept, its role, the example or step and a prediction the learner can test |
| Deepened | A previously used idea acquires a new rule, constraint or application | Where it appeared before, what was known and the new reasoning needed |
| Review | An established idea is reused without a new rule | A short reminder, prior chapter link and a place to recognize it here |

For example, Chapter 02 already shadows a string with a number. A later lesson on shadowing across nested scopes should link back to that example and explain which binding becomes visible again. Mark a newly introduced rule separately from familiar syntax.

Keep the record focused on the current chapter. Link to earlier records for provenance, especially when a topic returns after a gap. Separate course-only material from examples in the local source. Update existing entries in place, preserve personal notes and finish with a few things the learner can test. If a chapter is backfilled, check later classifications for direct conflicts and flag any remaining inconsistencies. Keep the HTML summary aligned.

## Teach through the page

For HTML work, read the [adaptation checklist](references/interactive-guide.md) and use the [working Chapter 02 page](../../../02_programming_a_guessing_game/index.html) as the reusable template. Keep its visual language and navigation. Fit the number of steps, examples and questions to the lesson.

- Explain each unfamiliar token in context. Connect syntax to types, values and observable behavior. Tell the learner when a rule is checked by the compiler and when an operation happens at runtime.
- Give new concepts the most space. For a deepened idea, start from the earlier example and change one thing. For review, offer a short reminder and a link back.
- Let the learner predict a result, vary a value or statement, then see the reason. Use an ordinary case and a plausible mistake. For ownership, show who owns each value and which reads, writes or moves are permitted at the selected line.
- Write original explanations. Use small examples and expandable detail for deeper rules. Keep the guide usable offline and leave the learner's Rust project untouched.

Verify the record, code snapshots, navigation and examples using the checklist. Report the paths, comparison baseline, checks performed and any unverified behavior.
