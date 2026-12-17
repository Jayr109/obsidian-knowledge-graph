---
title: "CSCE 421 HW4 Solutions — Language Models, Causal Masking, GPT"
type: source
tags: [homework, solutions, csce421, language-models, n-gram, causal-mask, transformers, gpt, teacher-forcing, autoregressive]
sources: []
course: CSCE 421
updated: 2026-11-25
---

Instructor-released solution key for Assignment 4 of [[CSCE 421]], Fall 2026. 2 pages, 100 points across three questions. The practical counterpart to [[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]]: the size of an n-gram table, why a decoder transformer trains in parallel but generates sequentially, and a GPT text-generation coding task.

> As with HW3, the key prints **answers only — the question text is not in the PDF**. Every mathematical answer was recomputed independently and is correct: the n-gram count was brute-forced for small $V$ and $n$, and the causal mask was checked numerically through a softmax.

## Q1 — Size of an n-gram Model (9 pts)

> Let $V$ be the vocabulary size. There are $V^{n-1}$ possible preceding token sequences, and each conditional distribution requires $V - 1$ independent probabilities (the last follows from normalization). Therefore, the number of independent entries is
>
> $$(V-1)\,V^{n-1},$$
>
> which **grows exponentially with $n$**. Counting all probabilities gives $V^n$ entries.

Two counts, and the difference between them is the point:

| Count | Value | Why |
|---|---|---|
| All entries | $V^n$ | one probability per (context, next token) pair: $V^{n-1}$ contexts × $V$ tokens |
| **Independent** entries | $(V-1)V^{n-1}$ | each conditional must sum to 1, so its last entry is forced |

Verified by enumeration for $(V,n) = (2,2), (3,2), (3,3), (4,3)$ — the formula matches the brute-force count every time.

This is the precise version of [[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]] slide 20's argument that *"the size of the probability tables grows exponentially"*, and why an LLM is better understood as a function **approximating** that table than as the table itself. See [[Large Language Models]].

> **This formula exposes an inconsistency on T10 slide 20**, which says *"when $|V| = 5k$, need $50{,}000^{3{,}000}$ conditional distributions."* For a 3,001-gram model the number of contexts is $|V|^{3000}$, so $|V| = 5{,}000$ gives $5{,}000^{3000}$ (about $10^{11097}$), not $50{,}000^{3000}$ (about $10^{14097}$). The PDF's font sizes confirm the slide really reads that way — it is not an extraction error. One of the two numbers is a typo on the slide; see the note on the T10 source page.

## Q2 — Training vs Generation in a Decoder Transformer (36 pts)

### (1) Why training is parallel

> During training, all ground-truth tokens are available (**teacher forcing**). A causal mask lets the Transformer predict the next token **at every position in parallel** without attending to future inputs. Thus all terms in $-\sum_n \log p(x_n \mid x_{<n})$ can be computed in **one forward pass**.

**Teacher forcing** is the name for feeding the model the *true* previous tokens rather than its own predictions. It is what makes the whole sequence's loss computable at once: position $n$ never has to wait for position $n-1$ to be *generated*, because the true $x_{n-1}$ is already in the input.

### (2) The causal mask, written out

For four tokens, the **additive** mask:

$$M = \begin{bmatrix} 0 & -\infty & -\infty & -\infty \\ 0 & 0 & -\infty & -\infty \\ 0 & 0 & 0 & -\infty \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

> Adding $M$ to attention logits before softmax makes all attention weights on future positions zero.

Row $i$ is the query at position $i$; column $j$ is the key it might attend to. Everything **above the diagonal** — a position looking at a later one — gets $-\infty$, and $e^{-\infty} = 0$, so after the softmax those weights vanish **and the remaining ones still sum to 1**. That renormalization is what T10 slide 25 means by *"set to zero… and then normalize the remaining elements."* Checked numerically: the upper triangle is exactly zero, every row sums to 1, and row 0 attends only to itself.

Why additive rather than multiplying by 0/1: multiplying the softmax *output* by a mask would leave rows that no longer sum to 1. Adding $-\infty$ to the *input* gets the zeros and the renormalization in one step.

### (3) What goes wrong without it

> Without the causal mask, a position may attend to later inputs **containing the token it is supposed to predict**. This **target leakage** makes training loss artificially low. During generation, these future tokens are unavailable, so generation accuracy can be poor.

The model learns to copy the answer from the input rather than predict it. Training looks excellent and generation fails — the same gap between a measured and an actual error that [[In-Sample and Out-of-Sample Error]] describes, created here by a leak rather than by [[Overfitting]].

### (4) Why generation is sequential

> Training has access to the full ground-truth sequence, but generation does not. Each next token must be conditioned on **previously generated** tokens, so standard autoregressive decoding is **sequential** even though computations within a single forward pass are parallelizable.

The asymmetry in one line: **train in parallel, generate one token at a time.** This is the computational side of T10 slide 27's training-vs-generation distinction, whose statistical side is exposure bias — the model trains on human text but generates from its own.

## Q3 — GPT for Text Generation (coding, 55 pts)

| Part | Points | Key's answer |
|---|---|---|
| 1 | 10 | A **tokenizer** converts raw text into a list of tokens, splitting it into words or subwords. Vocabulary size: **23** *(or the concept explanation)* |
| 2 | 5 | Maximum sequence length **128** *(or the concept explanation)* — set by the longest training sequence, the expected longest test sequence, and what generation requires |
| 3 | 10 | The causal step uses a **triangular matrix mask**; in the forward pass a mask also separates condition from target so that **loss is computed only on the target sequence** |
| 4 | 10 | Generation is iterative — predict the next token, **append it to the input**, repeat — ending when the end token `</s>` is predicted |
| 5 | 10 | Report your results |
| 6 | 10 | Open-ended; provide your insights |

A vocabulary of 23 suggests a small character- or symbol-level toy task rather than a real language — an inference, since the question text isn't in the key.

**Part 3 names two different masks in one answer**, and they are easy to conflate:

| Mask | Acts on | Purpose |
|---|---|---|
| **Causal (attention) mask** | attention logits | stops a position attending to later positions — the triangular $M$ above |
| **Loss mask** | per-token loss terms | excludes the condition/prompt tokens so only the generated target is scored |

The first is about what the model may *see*; the second is about what it is *graded on*.

## See Also

- [[Transformers]]
- [[Attention Mechanism]]
- [[Large Language Models]]
- [[Cross-Entropy Loss]]
- [[CSCE 421 T10 — Attention, Transformers, and Large Language Models]]
- [[CSCE 421]]
