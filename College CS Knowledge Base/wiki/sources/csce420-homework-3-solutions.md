---
title: "CSCE 420 Homework 3 Solutions — Fall 2026"
type: source
tags: [csce420, homework, hw3, solutions, answer-key, first-order-logic, resolution, set-of-support, prolog, fall-2026]
sources: []
course: CSCE 420
semester: Fall 2026
exam: final
updated: 2026-11-28
---

The **instructor's official released answer key** for Fall 2026 Homework 3, archived as `raw/CSCE420_HW3_Fall2026_solutions.pdf`. The assignment itself is at [[CSCE 420 Homework 3 — FOL, Resolution Prover, Prolog]].

> **This is the released key, not derived work.** Where it differs from your own working, the key is what grading follows. Every result below was also re-checked independently during ingest; all of them hold.

> **It overturns guidance this base gave earlier.** From 10-20 to 11-28 the HW3 page said premise 6 should become an *existential*. The key reads it as a *universal*, and the difference decides whether the proof exists at all — see Problem 1.

## Problem 1 — Proof by Resolution (30 pts)

**Translation.** Shorthand: K = Kid, L = Likes, B = Beagle, S = Super, F = Fly, T = Time.

| # | English | FOL |
|---|---|---|
| 1 | Every kid likes Snoopy | ∀x (K(x) → L(x, Snoopy)) |
| 2 | Whoever likes Snoopy likes all beagles | ∀x (L(x, Snoopy) → ∀y (B(y) → L(x, y))) |
| 3 | Underdog is a beagle and a superhero | B(Underdog) ∧ S(Underdog) |
| 4 | Every superhero can fly or time travel | ∀x (S(x) → (F(x) ∨ T(x))) |
| 5 | No beagle can time travel | ∀x (B(x) → ¬T(x)) |
| 6 | Garfield does not like all things that can fly | **∀x (F(x) → ¬L(Garfield, x))** |
| Goal | Garfield is not a kid | ¬K(Garfield) |

**Premise 6 is the crux.** The key reads it as *Garfield likes nothing that flies*. The other reading, *it is not the case that Garfield likes every flyer*, gives ∃x (F(x) ∧ ¬L(Garfield, x)), and under it **the theorem cannot be proved**: a world where Garfield is a kid, likes Snoopy and Underdog, and dislikes some unrelated flying thing satisfies every premise. A model search during ingest confirmed that such a world exists under the existential reading and none exists under the key's.

**Clause form.** Implications eliminated, conjunctions split, conclusion negated. *"No Skolem functions are needed for this formulation."*

| | Clause |
|---|---|
| C1 | ¬K(x) ∨ L(x, Snoopy) |
| C2 | ¬L(x, Snoopy) ∨ ¬B(y) ∨ L(x, y) |
| C3 | B(Underdog) |
| C4 | S(Underdog) |
| C5 | ¬S(x) ∨ F(x) ∨ T(x) |
| C6 | ¬B(x) ∨ ¬T(x) |
| C7 | ¬F(x) ∨ ¬L(Garfield, x) |
| C8 | K(Garfield) — the negated conclusion |

**Refutation.**

| New | Parents | Resolvent | Unifier |
|---|---|---|---|
| C9 | C1 + C8 | L(Garfield, Snoopy) | {x/Garfield} |
| C10 | C2 + C9 | ¬B(y) ∨ L(Garfield, y) | {x/Garfield} |
| C11 | C3 + C10 | L(Garfield, Underdog) | {y/Underdog} |
| C12 | C4 + C5 | F(Underdog) ∨ T(Underdog) | {x/Underdog} |
| C13 | C3 + C6 | ¬T(Underdog) | {x/Underdog} |
| C14 | C12 + C13 | F(Underdog) | {} |
| C15 | C7 + C11 | ¬F(Underdog) | {x/Underdog} |
| C16 | C14 + C15 | **empty clause** | {} |

Two chains meet at Underdog: being a kid forces Garfield to like Underdog (C9 → C11), and Underdog must fly because it is a superhero that cannot time travel (C12 → C14). Premise 6 then makes "likes a flyer" impossible. See [[Resolution]] and [[Unification]].

## Problem 2 — Resolution Theorem Prover (40 pts)

The prover is the sheet's two-pointer method with set of support: inner pointer at the first clause, outer at the first negated-conclusion clause, duplicates not appended, stop on the empty clause or when the outer pointer runs out.

**Default theorem** from the skeleton:

| | Clause |
|---|---|
| C0 | P ∨ Q ∨ ¬R |
| C1 | S ∨ ¬Q |
| C2 | T ∨ ¬S |
| C3 | ¬P — first set-of-support clause |
| C4 | R |
| C5 | ¬T |

Result: **success, 13 new non-empty clauses** before the empty clause. One contradiction path inside the run: T ∨ ¬S with ¬T gives ¬S; S ∨ ¬Q with ¬S gives ¬Q; P ∨ Q ∨ ¬R with ¬P gives Q ∨ ¬R; with R that gives Q; Q with ¬Q gives the empty clause.

**Unicorn theorem in CNF:**

| | Clause | From |
|---|---|---|
| U1 | ¬M ∨ I | M → I |
| U2 | M ∨ ¬I | ¬M → (¬I ∧ L), first half |
| U3 | M ∨ L | ¬M → (¬I ∧ L), second half |
| U4 | H ∨ ¬I | (I ∨ L) → H, first half |
| U5 | H ∨ ¬L | (I ∨ L) → H, second half |
| U6 | G ∨ ¬H | H → G |

| Conclusion | Negated | Outcome | New clauses |
|---|---|---|---|
| M | ¬M | **failure** | 4 |
| G | ¬G | **success** | 7 |
| H | ¬H | **success** | 6 |

Why: ¬H yields ¬I and ¬L, which lead to both ¬M and M. ¬G yields ¬H first and then the same contradiction. ¬M produces clauses but never a contradiction. The key adds: *"Clause counts can change with an equivalent clause ordering; the success/failure outcomes do not."* A simulation of the sheet's algorithm on the clause order above reproduced 13, 4, 7 and 6 exactly. See [[Resolution Strategies]].

## Problem 3 — Prolog Family Knowledge Base (30 pts)

**Facts.** Male: Charles, William, Harry, George, Louis, Archie. Female: Camilla, Diana, Catherine, Meghan, Charlotte. Spouses, each stored in both directions: Charles–Camilla, Charles–Diana, William–Catherine, Harry–Meghan. Biological parents: Charles and Diana of William and Harry; William and Catherine of George, Charlotte and Louis; Harry and Meghan of Archie. (The key spells *Camilla*; the sheet's tree prints *Camila*. Either works as long as the constant is consistent.)

**Relation definitions the key uses:**

| Relation | Definition |
|---|---|
| mother / father | biological parent of that sex |
| sibling | two **different** people sharing a biological parent |
| brother / sister | male / female sibling |
| nephew / niece | male / female child of a sibling |
| grandparent | biological parent of a biological parent |
| stepmother | the father's spouse who is not the biological mother |
| cousin | children of siblings, excluding the same person and siblings |
| uncle | male sibling of a parent |
| aunt | female sibling of a parent, **or the female spouse of an uncle** |

Note the asymmetry: *aunt* includes an uncle's wife, but *uncle* does not include an aunt's husband. It matters here because Query 4's answer exists only through the spouse clause.

**Query answers:**

| # | Query | Answer |
|---|---|---|
| 1 | Grandchildren of Charles | George, Charlotte, Louis, Archie |
| 2 | Married to William's brother | Meghan |
| 3 | Uncle of Charlotte | Harry |
| 4 | Aunt of Archie | Catherine |
| 5 | Nephews of Harry | George, Louis |
| 6 | Stepmother of William | Camilla |
| 7 | Who has siblings | William, Harry, George, Charlotte, Louis |
| 8 | Who has a female cousin | Archie |
| 9 | Who has a niece | Harry |

All nine were recomputed from the facts and the definitions above during ingest, and match. See [[Prolog]].

## See Also

- [[CSCE 420 Homework 3 — FOL, Resolution Prover, Prolog]]
- [[CSCE 420 Homework 2 Solutions — Fall 2026]]
- [[CSCE 420 Final Review]]
- [[Resolution]]
- [[Resolution Strategies]]
- [[Unification]]
- [[Prolog]]
- [[CSCE 420]]
