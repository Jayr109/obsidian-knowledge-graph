---
title: "CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization"
type: source
tags: [homework, solutions, csce421, cnn, convolution, resnet, batch-normalization, parameter-counting, lenet]
sources: []
course: CSCE 421
updated: 2026-11-18
---

Instructor-released solution key for Homework 3 of [[CSCE 421]], Fall 2026. 2 pages, 100 points across four questions. The practical counterpart to [[CSCE 421 T09 — Convolutional Neural Networks|T09]], covering conv-layer arithmetic, a ResNet block, and a worked [[Batch Normalization]] problem.

> **The key prints answers only — the question text is not in the PDF.** Where a question's inputs must be recovered from its answer, that is marked *reconstructed* below. Every printed number was recomputed independently and matches.

> **Exam relevance:** Q3 is a complete hand-worked batch-normalization calculation. Ji stated on 2026-10-07 that batch normalization **will be a question on the final exam**. This is the closest thing in the course to a model answer for it.

## Q1 — Conv Layer Output and Parameters (10 pts)

> Shape of the output feature map is **15 × 15 × 28**.
> Number of parameters: **3 × 3 × 3 × 28 + 28 = 784.**

Read the parameter count as the T09 rule:

```
(F x F x C_in) x K  +  K
 = (3 x 3 x 3) x 28 + 28      <- 28 filters, each 3x3 spanning 3 input channels, plus one bias each
 = 756 + 28 = 784
```

The output depth is 28 because there are 28 filters — one activation map each. **The bias is counted once per filter, not once per weight**, which is the step most easily dropped.

*Reconstructed:* the input's spatial size and the stride are not in the key. Input channels must be 3 (the filter depth). Two configurations reproduce the 15 × 15 output under $(N + 2P - F)/\text{stride} + 1$: $N = 31$, stride 2, no padding; or $N = 29$, stride 2, pad 1. The original sheet is needed to tell which.

## Q2 — ResNet Block with a Projection Shortcut (20 pts)

A residual block whose input has **128** channels and whose output has **256**, downsampling by 2.

**(1)** The identity shortcut no longer works — $F(x) + x$ requires the two to have the same shape, and they differ in both channels and spatial size:

> On the skip connection, we need **256 filters of size 1 × 1 × 128** to perform a 1 × 1 convolution to increase the channel number to match the output (**with stride 2** to match spatial dimensions).

This is the **projection shortcut**. The 1 × 1 convolution changes channel count without looking at spatial neighbours, and the stride halves $H$ and $W$ to match the main path. See [[CNN Architectures]] for why ResNet prefers the identity where it can — this is the case where it can't.

**(2)** Trainable parameters, ignoring biases:

```
  (3 x 3 x 128 x 256)    first conv,  128 -> 256  =  294,912
+ (3 x 3 x 256 x 256)    second conv, 256 -> 256  =  589,824
+ (1 x 1 x 128 x 256)    projection shortcut      =   32,768
                                                  ---------
                                                    917,504
```

Note the second conv dominates — its input is already 256 channels deep. The shortcut is cheap, about 3.6% of the block.

## Q3 — Batch Normalization by Hand (20 pts)

Four samples ($m = 4$), three features each. *Reconstructed inputs*, recovered from the key's centered vectors:

```
z1 = [12,  0, -5]
z2 = [14, 10,  5]
z3 = [14, 10,  5]
z4 = [12,  0, -5]
```

**(1) Mean, centering, variance, normalize.** Statistics are taken **per feature, across the batch**:

$$\mu = \frac{1}{m}\sum_{i=1}^{m} z_i = [13,\,5,\,0]^T$$

```
z1 - mu = [-1, -5, -5]      z2 - mu = [ 1,  5,  5]
z3 - mu = [ 1,  5,  5]      z4 - mu = [-1, -5, -5]
```

$$\sigma^2 = \frac{1}{m}\sum_{i=1}^{m}(z_i - \mu)^2 = [1,\,25,\,25]^T$$

$$\hat{z}_i = \frac{z_i - \mu}{\sqrt{\sigma^2 + \epsilon}} = \begin{bmatrix} -1 & 1 & 1 & -1 \\ -1 & 1 & 1 & -1 \\ -1 & 1 & 1 & -1 \end{bmatrix}$$

(rows are features, columns are samples). Every feature lands on exactly $\pm 1$ — feature 1 because its deviations are $\pm1$ over $\sqrt{1}$, features 2 and 3 because theirs are $\pm 5$ over $\sqrt{25}$. **Normalization erases the different scales entirely**, which is the whole point.

The variance divides by $m$, not $m - 1$. Batch norm uses the **biased** estimator.

**(2) Scale and shift.** With *reconstructed* $\gamma = [1,1,1]$ and $\beta = [0,\,-10,\,10]$:

$$\tilde{z}_i = \gamma\,\hat{z}_i + \beta = \begin{bmatrix} -1 & 1 & 1 & -1 \\ -11 & -9 & -9 & -11 \\ 9 & 11 & 11 & 9 \end{bmatrix}$$

With $\gamma = 1$ the spread is kept at unit variance and $\beta$ simply recentres each feature — feature 2 around $-10$, feature 3 around $+10$. This is the learned scale-and-shift that lets the network undo normalization where it helps.

**(3) Train vs test.**

> During **training**, batch normalization computes the mean and variance **within the mini-batch**. During **testing**, it uses the **moving mean and moving variance computed during training**.

**(4) Does batch size affect the test result?**

> **Batch size does not affect the testing result** because the mean and variance used during testing are **fixed and are calculated during training**.

Parts (3) and (4) are the train/test asymmetry stated as exam answers. Part (4) is the consequence worth internalizing: at test time a prediction depends only on its own input, never on what else was batched with it. See [[Batch Normalization]].

### How to compute this under exam conditions

The order that avoids errors:

1. Mean **per feature** (down each feature, across samples)
2. Subtract it to centre
3. Variance per feature from the centred values, divided by $m$
4. Divide each centred value by $\sqrt{\sigma^2}$ — ignore $\epsilon$ unless told otherwise
5. Apply $\gamma \odot \hat z + \beta$ elementwise, **per feature**

The standing warning applies here too: on the cross-entropy question Ji said **a formula alone earns zero credit**. Expect the same — carry it through to numbers.

## Q4 — LeNet on CIFAR-10 (50 pts)

Only Part 4 is described in the key:

> Train and evaluate the following two configurations on CIFAR-10:
> **(a)** Normalization preprocessing; LeNet **with** Batch Normalization and Dropout.
> **(b)** Rescaling preprocessing; LeNet **without** Batch Normalization or Dropout.
>
> Include the training logs and test accuracy of both models, and briefly compare and explain the observed performance differences.

An ablation: (a) adds input normalization, [[Batch Normalization]] and [[Dropout]] together; (b) strips all three. The key gives no target accuracy. The expected explanation follows from T09 — normalization equalizes the effective learning rate across weights, batch norm improves gradient flow and permits higher learning rates, and both batch norm and dropout regularize by injecting noise during training.

## See Also

- [[Batch Normalization]]
- [[Convolutional Neural Networks]]
- [[CNN Architectures]]
- [[Convolution]]
- [[Dropout]]
- [[CSCE 421 T09 — Convolutional Neural Networks]]
- [[CSCE 421]]
