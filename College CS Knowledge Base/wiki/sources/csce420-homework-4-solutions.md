---
title: "CSCE 420 Homework 4 Solutions — Fall 2026"
type: source
tags: [csce420, homework, hw4, solutions, answer-key, rubric, belief-networks, information-gain, perceptron, xor, gradient-descent, lenet, fall-2026]
sources: []
course: CSCE 420
semester: Fall 2026
exam: final
updated: 2026-12-06
---

The **instructor's released solution and grading rubric** for Fall 2026 Homework 4, archived as `raw/CSCE420_HW4_Fall2026_solutions_rubric.pdf`. The assignment is at [[CSCE 420 Homework 4 — Probability, Learning, Deep Learning]].

> **Released key, and every number was re-checked during ingest:** the joint probability, all three trees and gains, all nine perceptron weight sets, the XOR network, the derivative and the LeNet shapes. All hold. The rubric's grading lines are kept because they show what a grader looks for, which is the most useful thing to know the night before the final.

## Part 1 — Uncertainty

**P1 — joint probability.** Factor by parents, then look up each term, using complements where the variable is false:

P(J, ¬M, ¬A, E, ¬B) = P(J | ¬A) · P(¬M | ¬A) · P(¬A | E, ¬B) · P(E) · P(¬B) = 0.05 × 0.99 × 0.71 × 0.002 × 0.999 = **0.00007021971**

The two complements people miss: P(¬M | ¬A) = 1 − 0.01, and P(¬A | ¬B, E) = 1 − 0.29. *Graded on the factorization, the conditionals and complements, and the final value.* See [[Bayesian Networks]].

**P2 — intercausal inference.** With S = smoking, L = lightning, W = wildfire: **P(S | W) ≫ P(S | W, L)**, or the mirror **P(L | W) ≫ P(L | W, S)**. Once the fire is explained by one cause, the other becomes less likely (explaining away). *Either form earns full credit; condition on W on both sides and add the other cause on the right.*

**P3 — node ordering.** **(S, L, W) or (L, S, W)**: both causes before the effect, giving S → W ← L. *Either order of the two causes is full credit.*

## Part 2 — Learning

**P4 — depth-one trees** (example numbers by class):

| Attribute | Branch 0 | Branch 1 |
|---|---|---|
| A | Y: 6, 7, 10, 11, 13 · N: none | Y: 8 · N: 1, 2, 3, 4, 5, 9, 12, 14 |
| C | Y: 13 · N: 2, 5, 12, 14 | Y: 6, 7, 8, 10, 11 · N: 1, 3, 4, 9 |
| D | Y: 7, 8, 10, 13 · N: 1 | Y: 6, 11 · N: 2, 3, 4, 5, 9, 12, 14 |

*2 points per tree: correct root, 0/1 branches, and either the example lists or the class counts.*

**P5 — information gain by hand.** Parent: 6 Y, 8 N, so H = 0.985228 bits. Every attribute splits 5 / 9.

| Attr | H(0) | H(1) | Weighted | **Gain** |
|---|---|---|---|---|
| A | 0.000000 | 0.503258 | 0.323523 | **0.661705** |
| C | 0.721928 | 0.991076 | 0.894952 | 0.090276 |
| D | 0.721928 | 0.764205 | 0.749106 | 0.236122 |

**Test A first.** (Not asked, but recomputed: B gains 0.061 and E gains exactly 0, because E splits 3/4 on both sides.) *2 points per attribute for showing parent entropy, size-weighted branch entropy and gain; 1 point for choosing the highest.* See [[Decision Tree Learning]].

**P6 — information gain in Python.** Inputs: A = `[6,8]`, `[[5,0],[1,8]]`; C = `[[1,4],[5,4]]`; D = `[[4,1],[2,7]]`. Output 0.661705, 0.090276, 0.236122. The key's code:

```python
from math import log2
def entropy(counts):
    p = [n / sum(counts) for n in counts if n > 0]
    return -sum(x * log2(x) for x in p)
def infogain(parent, branches):
    weighted = sum(sum(b) * entropy(b) for b in branches)
    return entropy(parent) - weighted / sum(parent) if sum(parent) else 0.0
```

**8-point deduction if zero-probability terms are not handled** — 0 · log2 0 must count as 0. That is two-thirds of the problem.

**P7 — perceptron.** Input x̃ = (x₁, x₂, −1); predict 1 if **w · x̃ ≥ 0**, else 0; after each sample, **w ← w + α(y − ŷ)x̃**; stop when an epoch's average absolute error is zero or at the epoch cap. With α = 0.1 the boundary is w₁x₁ + w₂x₂ − w_b = 0.

| | Seed 1 | Seed 2 | Seed 3 | Epochs | Final mistakes |
|---|---|---|---|---|---|
| AND | (0.11182, 0.15046, 0.24416) | (0.16161, 0.09849, 0.21423) | (0.08565, 0.13681, 0.20127) | 8, 8, 11 | 0 |
| OR | (0.11182, 0.45046, 0.04416) | (0.06161, 0.09849, 0.01423) | (0.08565, 0.13681, 0.00127) | 6, 5, 6 | 0 |
| XOR | (−0.08818, −0.04954, −0.05584) | (−0.03839, −0.00151, 0.11423) | (−0.11435, −0.16319, 0.00127) | hit the 25-epoch cap | 2 of 4 |

Part (3), *zero error with no training?* **Yes for AND and OR**: (0.30, 0.30, 0.45) already computes AND and (0.30, 0.30, 0.15) computes OR, and a neighbourhood of nearby random weights does too. XOR cannot be learned by one unit because its two classes have the same midpoint, so no single line separates them. *18 points for the implementation (per-sample updates, epoch error, stopping rule, boundary plots), 3 per function for multiple seeded runs with reported boundaries, 3 for the AND/OR explanation.* See [[Perceptron]].

**P8 — XOR from three perceptrons:** two hidden units for **OR** and **NAND**, an output unit for **AND**.

- h₁ = step(x₁ + x₂ − 0.5) — OR
- h₂ = step(1.5 − x₁ − x₂) — NAND
- ŷ = step(h₁ + h₂ − 1.5) — AND

| x₁ | x₂ | h₁ (OR) | h₂ (NAND) | ŷ |
|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |

In input space the output is 1 on the **strip 0.5 ≤ x₁ + x₂ ≤ 1.5** between the two parallel lines. *2.5 points for a three-unit network computing XOR, 2.5 for each unit's boundary drawn and labelled; a Playground screenshot is acceptable.* This is three units in two layers, the unit count the sheet warned about.

**P9 — gradient descent.** E(w) = ¼ w(w − 3)(w − 1)(w + 4) = ¼(w⁴ − 13w² + 12w), so **dE/dw = w³ − (13/2)w + 3** and **Δw = −α[w³ − (13/2)w + 3]**. Any equivalent form is full credit. See [[Gradient Descent]].

## Part 3 — Deep Learning

**P10 — LeNet on MNIST.**

| Layer | Output | Purpose |
|---|---|---|
| Input | 28 × 28 × 1 | pixels scaled to [0, 1] |
| 5 × 5 conv + ReLU | 24 × 24 × 25 | 25 learned filters detect local patterns |
| 2 × 2 max pool | 12 × 12 × 25 | keep the strongest response per block |
| 5 × 5 conv + ReLU | 8 × 8 × 25 | combine patterns across maps |
| 2 × 2 max pool | 4 × 4 × 25 | shrink before classifying |
| Flatten + dense + ReLU | 84 | 400 values → 84 features |
| Dense | 10 | one score per digit; softmax in the loss |

The shape rule worth having for the exam: a 5 × 5 convolution with no padding takes 5 − 1 = **4** off each side length, and a 2 × 2 pool halves it: 28 → 24 → 12 → 8 → 4.

Example run: **99.14%** test accuracy (9,914 / 10,000), trained on 58,000 images with 2,000 for validation, over 8 epochs as the learning rate stepped down 0.001 → 0.00075 → 0.0003. *5 points each: the model above 99%, your own layer comments, the 5 × 5 kernel grid, the 5 × 5 feature-map grid for a digit 3.* See [[Convolutional Neural Networks]].

## See Also

- [[CSCE 420 Homework 4 — Probability, Learning, Deep Learning]]
- [[CSCE 420 Homework 3 Solutions — Fall 2026]]
- [[CSCE 420 Final Review]]
- [[Bayesian Networks]]
- [[Decision Tree Learning]]
- [[Perceptron]]
- [[Gradient Descent]]
- [[Convolutional Neural Networks]]
- [[CSCE 420]]
