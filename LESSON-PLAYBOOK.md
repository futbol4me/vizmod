# Lesson playbook (draft, 2026-12-13)

Goal: lesson 1 (Matrix Chalk Talk) took about a month. Aim for two weeks on lesson 2.
Change this page after every lesson. Turn a step into a skill only once it has worked twice.

| Step | What happens | Done when | Hours |
|---|---|---|---|
| 1. Dump | Ed talks, sketches, pastes a script | The idea is on paper, rough is fine | |
| 2. Storyboard | One line per section: what students drag, what they should notice | Ed approves every line | |
| 3. Build | Plain English to VizMod to Desmos | Every graph loads without errors | |
| 4. Council | A second AI checks for wrong math, giveaway answers, confusing steps | Findings fixed or dropped by Ed | |
| 5. Drag test | Ed drags every graph, on laptop and phone | Ed would use it in class | |
| 6. One teacher | Someone else tries it | Their notes are written down | |
| 7. Look back | What was slow, what was redone, what to standardize | This page is updated | |
| 8. Reef harvest | Claude turns the lesson into Reef's prompt: 2–4 turn-sized examples in `extension/cheatsheet.json` (Ed's typed words when the live log has them), new AGENTS.md rules as `defaults`, test `expect`s that break a rule rewritten. Bench before and after (`node tools/run-core-cases.js --out logs/bench/<date>-<lesson>.json`); drop an example if the score falls | Cheatsheet `version` is today; IDEAS.md Log has the before/after score | |

## Already standard
- Graph layers: "vizmod prompt:" note, ": " VizMod lines, Desmos (`tools/chalktalk/build.js`).
- Notebook source of truth: edit in the panel (**Save local** → `graphs/<name>.json`) or via `tools/nb-cell.js`; no new per-lesson `sections.js` / `build.js` folders.
- Build never solves the student's problem. Ed's drag is the check.

## Slow or redone so far (from 2026-12-13)
- A compiler limit found late, such as labels not filling in: check the looks you need in step 3, early.
- Checking graphs one by one: render them all onto one contact sheet.
