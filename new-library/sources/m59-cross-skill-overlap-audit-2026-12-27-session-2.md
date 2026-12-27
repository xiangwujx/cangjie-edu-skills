# m59 cross-skill overlap audit — 2026-12-27 session 2

## Scope

Line-by-line comparison of the four macro-design candidates:
- `pebble-in-pond-content-first-design.md`
- `problem-centered-whole-task-design.md`
- `task-progression-complexity-design.md`
- `problem-centered-component-in-context-sequence.md`

The 2014 review by Necip Serdar Sever (*Contemporary Educational Technology*, 5(4), pp.341–344) is used only as secondary evidence to locate chapter functions. It describes Ch.5 as combining content and interaction into coherent prescribed instructional-event sets; Ch.6 as integrating individual-skill strategies into problem-solving strategies; Ch.7 as organizing courses around problem progressions; Ch.8 as structural frameworks and learner interaction. It is not used as a substitute for Merrill's 2012 text.

## Findings

### A. Pebble macro model vs whole-task specification

Current role separation is broadly sound:
- `problem-centered-whole-task-design` defines the target performance and specifies the overall task (inputs, outputs, process, quality criteria).
- `pebble-in-pond-content-first-design` governs the multi-ripple content-first design workflow and its traceability.

Overlap exists in selecting the representative overall task and turning it into a task specification. Recommended boundary:
- Whole-task Skill owns the quality and completeness of the target task specification.
- Pebble Skill consumes that specification and orchestrates the downstream design ripples; it should not restate a second full task-definition procedure.

No deletion/merge recommended.

### B. Task progression vs component-in-context sequence

This is the strongest duplication:
- `task-progression-complexity-design` defines complete task units, task-family similarity, complexity dimensions, progression, coverage and increasing transfer demands.
- Its current Execution step 6 also prescribes inserting component teaching into each task stage; step 7 prescribes reducing guidance.
- `problem-centered-component-in-context-sequence` gives a much more detailed 12-step method for scheduling each component's first Tell/Show, repeated Show, transition to Do, supplementary teaching, and repeated return to whole-task performance.

Recommended boundary:
- Task-progression Skill owns task sequence architecture: task family, completeness, complexity, diversity, order and coverage.
- Component-in-context Skill owns the instructional orchestration within that sequence: when each component is introduced, taught, demonstrated again, applied and revisited in whole-task performance.
- Task-progression Skill should refer to the component-in-context Skill for detailed component-event scheduling rather than duplicate that procedure.
- Guidance fading should be coordinated with `application-feedback-coaching-fade`; task-progression may specify only the progression-level requirement that learner independence increases across stages.

Keep both Skills; revise their boundary and cross-reference rather than merge.

### C. Whole-task specification vs component analysis

Current separation is mostly sound:
- Whole-task Skill identifies the overall task, output, process and acceptable performance.
- Component-analysis Skill identifies repeated steps, outputs, defining/ordering attributes, procedures and demonstrations needed across the task family.

Potential duplication at the step that decomposes overall performance into problem/task/operation/action layers. Keep this decomposition in the whole-task Skill as a task-level diagnostic; component-analysis should focus on Merrill's component-analysis procedure and the content/skill types. Do not let the component-analysis Skill redefine the overall task.

### D. Component analysis vs structural framework

Keep separate:
- Component analysis identifies what knowledge/skills and task elements are required, and how they relate to task outputs.
- Structural-framework design constructs a learner-facing representation of important relationships and uses it for guidance, coaching and reflection.

A task map produced during analysis is not automatically a learner-facing instructional framework. Require explicit conversion and a learner-use rationale before the same diagram serves both purposes.

## Cross-check against the chapter map

Secondary 2014 review suggests a chapter progression:
- Ch.3 component content;
- Ch.4 interaction events and their support features;
- Ch.5 coherent instructional strategies;
- Ch.6 integrated problem-solving strategy;
- Ch.7 problem-centered progression;
- Ch.8 structural frameworks and peer interaction;
- Ch.9 multimedia;
- Ch.10 course critique.

This reinforces a layered architecture rather than collapsing all related procedures into one mega-Skill. It also indicates that the current 15 candidates need a final check that Ch.5 strategy composition and Ch.6 problem-solving strategy are not both claimed by the same candidate without clear boundaries. No 2012 chapter body for Ch.3–10 has been obtained, so these remain provisional responsibility hypotheses.

## Required next audit

1. Compare `tell-show-ask-do-instructional-interactions.md`, `demonstration-outcome-alignment.md`, and `application-feedback-coaching-fade.md` line by line. Preserve interaction grammar, demonstration selection, and application/feedback/coaching as separate functions.
2. Compare `problem-centered-component-in-context-sequence.md` with `pebble-in-pond-content-first-design.md` to ensure the former does not become a second full macro-design model.
3. Compare `e3-course-critique-audit.md` with all method Skills; it should evaluate and reference them, not duplicate their full procedures.
4. Verify Ch.5 and Ch.6 responsibilities against author primary texts where possible; the 2014 review alone is insufficient for final claims.

## Status

This is a boundary audit only. No Skill was deleted, merged, or promoted. All 15 candidates remain draft. m59 remains open; do not proceed to m60.
