---
title: "CSCE 489 Syllabus — AI Tools for Inference and Planning (Spring 2027)"
type: source
tags: [csce489, syllabus, follow-on-course, logic, planning, prolog, sat, temporal-logic, spring-2027]
sources: []
course: CSCE 489
updated: 2026-11-28
---

Syllabus (version 3) for a **Spring 2027** special-topics course, found in an `unfiled` folder of the CSCE 420 course export and archived as `raw/CSCE489_Spr27_AI_Tools_for_Inference_and_Planning_syllabus.pdf`. It appears to have been posted for CSCE 420 students as a follow-on option: its prerequisite is **CSCE 420 or instructor permission**. It is not a CSCE 420 source and has no bearing on CSCE 420 exams.

> Nothing in the export says you are enrolled. This page records the course so it can be weighed as a next step.

## Course Facts

| | |
|---|---|
| Course | CSCE 489-501, Special Topics in AI Tools for Inference and Planning; stacked with CSCE 689 |
| Instructor | Thomas Ioerger |
| Meets | Tu/Th 9:35–10:50, 105 HRBB; 3 credits |
| Text | Russell & Norvig, *AIMA* 4th ed. (the CSCE 420 text), plus research papers |
| Grading | programming assignments 80%, individual final project 20%; A ≥ 90, B ≥ 80, C ≥ 70, D ≥ 60 |
| Late work | −10% per day, pro-rated |
| Key dates | first assignment batch Feb 28, 2027; second April 9, 2027; final project May 5, 2027 |
| AI tools | not allowed for substantive work |

Assignments are committed to a private GitHub repository shared with the instructor, reviewed in one-on-one meetings, in any language. Undergraduates use existing tools; graduate students in CSCE 689 also implement algorithms such as unification and back-chaining. The final project is written up as a research paper.

## Schedule, and Where It Picks Up From CSCE 420

| Wk | Topic | Tool | CSCE 420 groundwork |
|---|---|---|---|
| 1 | SAT; DPLL, heuristics, conflict-driven clause learning | MiniSat | [[Normal Forms]] |
| 2 | FOL inference: unification, forward chaining (Rete), backward chaining | CLIPS | [[Unification]], [[Forward and Backward Chaining]] |
| 3 | Resolution refutation and heuristics | Vampire | [[Resolution]], [[Resolution Strategies]] |
| 4 | Complexity of inference: Cook's theorem, Herbrand's theorem, QBF, semi-decidability of FOL | — | — |
| 5 | Prolog; negation as failure and the closed-world assumption; constraint logic programming | Prolog | [[Prolog]] |
| 6 | SMT | Z3 | — |
| 7 | Description logics, ontologies, OWL/RDF | Protégé | — |
| 8 | Interval logic; situation calculus and GOLOG; default reasoning for the frame problem; answer set programming | GOLOG, Clingo | [[Situation Calculus]], [[Frame Problem]] |
| 9 | PDDL action representation; SatPlan | SatPlan | — |
| 10 | Forward state-space search, FF and heuristics; goal regression | FF | [[A* Search]] |
| 11 | Partial-order planning, GraphPlan; complexity of planning | GraphPlan | — |
| 12 | Modal logic; possible-worlds semantics; tableaux | — | — |
| 13 | Temporal logic (LTL, CTL); model checking | NuSMV | — |
| 14 | Epistemic logic (S5, KD45) for multi-agent systems | — | — |
| 15 | Finals week: final project due | — | — |

In short, it continues CSCE 420's logic and planning half (Decks 3 and 4) rather than its learning half, and swaps exams for tool-based programming.

## Learning Outcomes

- O1: judge when SAT, forward chaining or resolution fits a reasoning problem, and compare logics by expressiveness and completeness.
- O2: write programs in Prolog, MiniSat and CLIPS.
- O3: solve planning problems with forward state-space search, goal regression, GraphPlan and partial-order planning, and implement PDDL operators for FF.
- O4: use temporal and epistemic logic to reason about time and beliefs in multi-agent systems.

Pages 4–7 are standard Texas A&M policy statements (attendance, makeup work, nondiscrimination, ADA, pregnancy accommodations, mental health, FERPA, free speech) and were not summarized.

## See Also

- [[CSCE 420]]
- [[CSCE 420 Lecture 3 — Logic and Automated Theorem Proving]]
- [[CSCE 420 Lecture 4 — Planning]]
- [[Prolog]]
- [[Resolution]]
