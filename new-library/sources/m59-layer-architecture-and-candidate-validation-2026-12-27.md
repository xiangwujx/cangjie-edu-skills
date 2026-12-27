# m59 strategy-layer architecture and candidate validation — 2026-12-27

## Scope

This audit continues the 2012 target-book review and checks the current GitHub candidate files against the hierarchy visible in Merrill's author-provided Chapter 2 iBook excerpt and the 2012 book's official chapter map. It does not claim access to the full 2012 Chapters 3–22.

## New source check

Wiley's official product page confirms the 2012 edition, ISBN 978-0-470-90040-6, November 2012, 528 pages, and exposes the contents, index and Chapter 1 excerpt. The official contents places:
- Chapter 3 Instructional Content, pp.47–68
- Chapter 4 Instructional Interaction, pp.69–86
- Chapter 5 Instructional Strategies, pp.87–120
- Chapter 6 Instructional Strategies for Problem Solving, pp.121–148
- Chapter 7 Problem-Centered Instructional Strategy, pp.149–170
- Chapter 8 Structural Frameworks and Learner Interaction, pp.171–190
- Chapter 9 Multimedia Implementation, pp.191–218
- Chapter 10 Critiquing Instructional Strategies in Existing Instruction, pp.219–246
- Chapter 11 Pebble-in-the-Pond Model, pp.249–272
- Chapters 12–19 cover functional prototypes, problem prototype, problem progression, component skills, structural/peer enhancements, final prototype, assessment/evaluation and design checklist.
Official source: https://www.wiley.com/en-gb/shop/general-introductory-business-management/first-principles-of-instruction-p-9780470900406

OverDrive confirms an ebook record for the same ISBN and publisher, but its public record does not expose the book body or confirm any specific library's lending availability:
https://www.overdrive.com/media/1093929/first-principles-of-instruction

## Critical architecture finding

The author-provided Chapter 2 project excerpt contains a concept diagram that distinguishes a layered progression:
1. instructional content,
2. instructional interaction,
3. instructional strategies,
4. problem-solving strategies,
5. problem-centered instructional strategy.

This is direct author-provided Chapter 2 visual evidence, but the diagram is a project excerpt, not continuous chapter prose. It establishes that Chapters 5 and 6 represent distinct aggregation layers above Chapters 3 and 4 and below Chapter 7.

The current 15 candidates have event mapping and task-centered sequencing, but no dedicated candidate that explicitly owns:
- the composition of content and interaction events into coherent instructional strategies (Chapter 5); and
- the integration of component instructional strategies into problem-solving strategies (Chapter 6).

The two missing layers must not be collapsed into the existing Tell/Show/Ask/Do event mapping or the Chapter 7 problem-centered sequence.

## Candidate-file validation

Files re-read from the current default branch:
- tell-show-ask-do-instructional-interactions.md
- demonstration-outcome-alignment.md
- application-feedback-coaching-fade.md
- e3-course-critique-audit.md
- pebble-in-pond-content-first-design.md
- structural-framework-design.md

Findings:

1. Tell—Show—Ask—Do now correctly limits its responsibility to event definitions and component-type applicability. Its current B section explicitly reserves strategy composition and problem-solving strategy integration for Chapters 5 and 6. This is a sound boundary. It remains based chiefly on 2007/2009 independent Merrill texts; the 2012 Chapter 4 body is not yet available.

2. Demonstration design now consumes the event mapping and owns Show-specific design. It does not need to repeat the full five-type event matrix. However, parts-of remains a version-sensitive issue: 2006 author text and 2009 E3 tables do not give identical event mappings. Do not resolve the 2012 rule from the discontinuous p.39 fragment.

3. Application/feedback/coaching now consumes the Do mapping and owns application tasks, feedback, coaching and fading. Its use of the 2012 p.39 excerpt is appropriately limited: Level 0 information, learning improvement from adding demonstration, and Level 2 adding application to information plus demonstration. The excerpt is cut off during a later content-type discussion, so it does not support a complete five-type 2012 application matrix.

4. E3 course critique is appropriately an evaluation orchestrator and explicitly points design repairs to specialist Skills. It distinguishes the Course Critique Checklist from the Chapter 19 e3 ID Checklist. Its detailed procedures remain substantially grounded in the 2009 author paper, not yet verified against 2012 Chapter 10.

5. Pebble macro-design correctly reserves Chapters 12, 17, 18 and 19 as target-book-specific design themes whose procedures are not yet known. It must not absorb prototype design, prototype finalization, assessment/evaluation or checklist rules without reading those chapters.

6. Structural-framework design remains a plausible Chapter 8 candidate but is supported mainly by independent Merrill 2009 text and a limited 2012 p.39 knowledge-structure/guidance fragment. It must not claim complete Chapter 8 coverage.

## Decision

- Do not add new Skills solely from chapter titles or the Chapter 2 diagram.
- Preserve the two explicit coverage gaps (Chapter 5 and Chapter 6) until continuous 2012 chapter text is obtained.
- Preserve the current separation: event mapping → instructional strategy composition → problem-solving strategy integration → problem-centered instructional sequence.
- Preserve all candidate statuses as draft.
- Do not declare m59 complete or proceed to m60.

## Next audit actions

1. Continue seeking lawful access to the 2012 ebook through a library/OverDrive route; public OverDrive metadata alone is not body-text access.
2. Continue checking Merrill's own independent papers for corroborating procedures, with year/source boundaries visible.
3. Inspect the remaining candidate files for claims that accidentally cross the Chapter 5/6 boundary.
4. After target text is obtained, create or revise candidates only from the relevant chapter's actual procedures and verify inputs, outputs, decision rules, exceptions and stopping criteria.
