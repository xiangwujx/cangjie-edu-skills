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
