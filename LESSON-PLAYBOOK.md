# Lesson playbook (draft, 2026-12-13)

Goal: lesson 1 (Matrix Chalk Talk) took about a month. Aim for two weeks on lesson 2.
Change this page after every lesson. Turn a step into a skill only once it has worked twice.

| Step | What happens | Done when | Hours |
|---|---|---|---|
| 1. Dump | Ed talks, sketches, pastes a script | The idea is on paper, rough is fine | |
| 1b. Who is it for? | Fill in the learner card below. If Ed hasn't said the level, ask one short question before writing | The card is at the top of the lesson | |
| 2. Storyboard | One line per section: what students drag, what they should notice | Ed approves every line | |
| 3. Build | Plain English to VizMod to Desmos | Every graph loads without errors | |
| 3b. Stranger check | A fresh AI, playing the student on the card, sees only the student text and pictures and says what confused it | Every confusion is fixed or dropped by Ed | |
| 4. Council | A second AI checks for wrong math, giveaway answers, confusing steps | Findings fixed or dropped by Ed | |
| 5. Drag test | Ed drags every graph, on laptop and phone | Ed would use it in class | |
| 6. One teacher | Someone else tries it | Their notes are written down | |
| 7. Look back | What was slow, what was redone, what to standardize | This page is updated | |
| 8. Reef harvest | Claude turns the lesson into Reef's prompt: 2–4 turn-sized examples in `extension/cheatsheet.json` (Ed's typed words when the live log has them), new AGENTS.md rules as `defaults`, test `expect`s that break a rule rewritten. Bench before and after (`node tools/run-core-cases.js --out logs/bench/<date>-<lesson>.json`); drop an example if the score falls | Cheatsheet `version` is today; IDEAS.md Log has the before/after score | |

## The learner card (trial, 2026-12-24)
Ed's spoken ideas are raw material. This card decides how they turn into words for a student. It goes at the top of every lesson draft:

- **Who:** level and course
- **Already knows:**
- **Hasn't met yet:** words the lesson can't use without explaining them
- **Leaves with:** one sentence the student could say
- **Name it?** which formal words appear, and in which picture

The same picture can serve different levels. What changes is the words, the numbers, and how far it goes. For the dot product:

| | Middle school | Community college |
|---|---|---|
| Idea | How long is the shadow one arrow makes on another? | One number for how much two arrows point the same way, found two ways |
| Numbers | Whole numbers and simple halves; negatives with care | Decimals, negatives, coordinates |
| Formal words | None needed | "Dot product"; cosine if the class has met it |
| Stops at | The shadow, and when it disappears | Multiply the x's, multiply the y's, add |

## The page shape (trial, 2026-12-24)
Every picture in a notebook follows the same order, at every level:

1. **A question** as the heading.
2. **What you're looking at:** name everything new in the picture.
3. **What to do:** one action, in bold.
4. **What to notice:** two or three questions, with no answers.
5. **What we found:** the answer opens the *next* section, after students have had their try.

A formal word appears only after students have seen the thing it names.

## Already standard
- Graph layers: "vizmod prompt:" note, ": " VizMod lines, Desmos (`tools/chalktalk/build.js`).
- Notebook source of truth: edit in the panel (**Save local** → `graphs/<name>.json`) or via `tools/nb-cell.js`; no new per-lesson `sections.js` / `build.js` folders.
- Build never solves the student's problem. Ed's drag is the check.

## Slow or redone so far (from 2026-12-13)
- A compiler limit found late, such as labels not filling in: check the looks you need in step 3, early.
- Checking graphs one by one: render them all onto one contact sheet.
