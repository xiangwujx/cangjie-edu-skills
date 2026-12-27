# m59 execution-boundary audit and corrections — 2026-12-27

## Scope

Re-read the execution and boundary sections of the remaining candidate Skills, focusing on whether the earlier role-separation decisions are actually reflected in executable steps.

## Findings and writes

### 1. problem-centered-component-in-context-sequence.md

Found a residual overlap: steps 10–11 still instructed this Skill to reduce coaching support as the task sequence progressed, while application-feedback-coaching-fade owns the operational decision and procedure for withdrawing prompts, feedback and coaching.

Corrected:
- Component-sequence Skill now checks whether repeated demonstrations remain necessary.
- It records learner performance and support needs.
- The application-feedback-coaching-fade Skill decides whether and how prompts, feedback and coaching are faded.
- The final representative task still requires independent integration of all required components.
- Output wording changed from a duplicated fading record to an application-timing/support-needs record.

GitHub update succeeded; the file was fetched again and the delegation wording verified.

### 2. structural-framework-design.md

Found another residual overlap: its application steps included designing feedback/coaching and fading support. These belong to application-feedback-coaching-fade.

Corrected:
- Structural-framework Skill now specifies how the learner calls and uses the support structure during application.
- Application task design, feedback, coaching and fading are delegated to the application-support Skill.
- Its own validation checks whether the learner can correctly invoke the support structure.

GitHub update succeeded; the file was fetched again and delegation wording verified.

## Other execution-boundary checks

- component-knowledge-skill-analysis distinguishes task decomposition (steps, artifacts, attributes, procedures) from the separate five-type instructional-content classification. It correctly avoids treating all components as independent Do skills.
- task-progression-complexity-design now delegates component teaching timing to the component-in-context Skill and operational fading to the application-support Skill.
- structured-peer-interaction delegates task sequence, experience content, demonstration accuracy, application task standards and integration goals to their respective Skills. It remains optional, not a universal requirement.
- integration-transfer-public-performance distinguishes reflection, creating personal uses and public demonstration; peer critique is delegated to the peer-interaction Skill.
- multimedia-instructional-fit remains focused on the instructional function and cognitive relevance of media, not the design of the underlying event or course-evaluation rubric.
- complex-task-performance-scaling-assessment remains a learner-performance measurement candidate based on Merrill's 2006 independent paper; it is not a course-quality or instructional-prototype evaluation tool.

## Status

These two residual overlaps have been corrected in the actual candidate files. All 15 candidates remain draft. The 2012 Chapters 3–22 are still not available as continuous body text; these corrections improve internal execution boundaries but do not establish full target-book coverage.

### 3. task-progression-complexity-design.md

A residual output-level overlap remained: the output line named a “guidance fading and assessment arrangement,” even though this Skill now delegates operational fading to the application-support Skill and complex-task performance assessment to the measurement Skill.

Corrected output to:
- task progression diagram;
- complete task portrayal set;
- new components added at each stage;
- independence requirements at each stage;
- assessment-task interface.

This keeps the progression Skill responsible for instructional sequence architecture while exposing the data needed by the separate assessment Skill. GitHub update succeeded.

### 4. Skill handoff graph correction

The cross-Skill handoff contract initially placed Tell/Show/Ask/Do event mapping after the component-in-context sequence. That order was inconsistent with the actual dependency: the sequence Skill must consume the event applicability map to decide when each valid event enters the fixed task progression.

Corrected the handoff graph to:
whole-task specification → task progression → component analysis → Tell/Show/Ask/Do applicability mapping → component-in-context scheduling → Show/Do implementation.

The component-in-context contract now explicitly receives the event applicability map and outputs a task–component–event timing matrix plus support-needs record. It does not own event classification or coaching fade. GitHub update succeeded.

The dependency correction exposed one matching contract omission in the candidate file itself: the component-in-context Skill used the event applicability map but did not list it as a formal A1 input. Added the Tell/Show/Ask/Do applicability matrix to A1 and made it an explicit E-step input. Update succeeded.

### 5. Formal A1 input contract audit

A1 inputs were checked against actual E-step dependencies and the cross-Skill handoff contract. Four missing explicit inputs were corrected:
- task-progression-complexity-design now explicitly receives the whole-task specification and observable performance criteria from the whole-task Skill;
- demonstration-outcome-alignment now explicitly receives the Tell/Show/Ask/Do applicability map;
- application-feedback-coaching-fade now explicitly receives the same event applicability map;
- multimedia-instructional-fit now explicitly receives the event applicability map and established demonstration/application requirements.

The component-in-context Skill's event-map input was corrected in the preceding step. All updates succeeded. This closes several hidden interface assumptions: downstream Skills must list in A1 the upstream outputs they actually consume.

## Stop-condition recheck and corrections — 2026-12-27

A fresh full-file check contradicted an earlier 15/15 stop-condition claim: only 5 candidates had an explicit “停止条件” section. The remaining 10 were corrected with role-specific stopping criteria:

- application-feedback-coaching-fade: independent performance across varied new situations; restore support if performance remains unstable.
- component-knowledge-skill-analysis: stop decomposing when all required task components are traceable and sufficient for instructional design; avoid over-decomposition.
- demonstration-outcome-alignment: stop when applicable Show events accurately portray the target; do not force Show where the event map does not prescribe it.
- e3-course-critique-audit: stop when all applicable evidence is reviewed, uncertainty is recorded, and repair priorities are documented; do not score unobserved items.
- integration-transfer-public-performance: stop the current cycle after reflection, personal use and public performance evidence are recorded; keep transfer pending until actual use is observed.
- multimedia-instructional-fit: stop when each retained medium has an instructional function, irrelevant/competing elements are removed, and learner testing shows no interference; mark unverified effects as pending.
- pebble-in-pond-content-first-design: stop macro orchestration when stage inputs/outputs are traceable; do not claim unverified 2012 prototype/finalization/evaluation/checklist procedures are complete.
- prior-experience-activation: stop when relevant experience is activated or supplied and connected to the new task; do not force recall of absent or irrelevant experience.
- problem-centered-whole-task-design: stop when inputs, outputs, process, criteria and representative portrayal are specified and components are traceable.
- structured-peer-interaction: stop when peer interaction serves a phase objective and produces usable evidence; omit activities that only repeat information or add no value.

Full re-read of all 15 candidate files after the updates:
- 15 files; 15 unique IDs;
- 15/15 draft;
- R/I/A1/A2/E/B complete 15/15;
- output definition 15/15;
- explicit stopping condition 15/15;
- original-text evidence-boundary section 15/15;
- exceptions: 0.

This is a structure and workflow recheck only. It does not establish full 2012 target-book chapter coverage or method validation.

### 6. Component-sequence circularity and event-timing correction

A deeper dependency check found that the component-in-context Skill listed demonstration materials, application exercises and feedback/coaching rules as A1 inputs, even though those are downstream products of the Show/Do implementation Skills. This created an avoidable circular handoff.

Corrected:
- A1 now receives only the whole-task specification, fixed task sequence, component map, event applicability matrix, learner readiness/prior-experience information and task performance criteria.
- It outputs the timing of Tell/Show/Ask/Do events and the requirements for additional demonstration/application.
- It does not receive or author the demonstration materials, Do exercises, feedback or coaching plan.
- The demonstration Skill, application-support Skill and multimedia Skill now explicitly receive the task–component–event timing matrix as an implementation input.
- The sequence Skill's E steps now schedule the presentation of the whole task and component events, while the detailed demonstration is delegated to the demonstration Skill and Do practice/coaching fade to the application-support Skill.
- The residual sentence claiming this Skill itself reduces coaching support was removed; coaching fade remains owned by application-feedback-coaching-fade.

The handoff contract was updated to reflect the same input/output order. GitHub writes succeeded.

## Merrill 2009 E3 table-number cross-check

Re-read the original author PDF and checked the table headings against the evaluation procedure. The article's introduction and actual table titles establish: Table 1 = Course Evaluation Form; Table 2 = Instructional Event Summary; Table 3 = Demonstration Quality Rubric; Table 4 = Application Quality Rubric.

The procedure's step 4 contains an internal author-text typo (“Tables 4 and 5”), but the very next sentence identifies demonstration as Table 3 and application as Table 4. The candidate e3-course-critique-audit correctly uses Tables 3 and 4 and needs no edit. Recorded in m59-2009-e3-table-number-crosscheck-2026-12-27.md. This is 2009 source validation, not 2012 Chapter 10 coverage.
