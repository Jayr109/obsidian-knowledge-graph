---
title: "CSCE 421 Final Review"
type: source
tags: [csce421, exam, final, review, scope, study-guide]
sources: []
course: CSCE 421
exam: final
updated: 2026-11-30
---

Everything Shuiwang Ji has said about the [[CSCE 421]] **final exam**, collected in one place. Earlier items were stated piecemeal in lecture across the semester; the final-review lecture of 2026-11-30 adds to them. Statements are the instructor's unless marked otherwise.

## At a glance — the final-exam themes (2026-11-30)

Everything Ji listed in the final-review lecture, in the order he gave it. Details for each are in the sections below.

| # | Theme | Status | What to be able to do |
|---|---|---|---|
| 1 | **Convolution layer** | *"the most important thing"* | given the input maps, filter size, padding and stride (default 1): output maps, output size, parameters, filters, biases |
| 2 | Max pooling | on | know it has **0 parameters** and doesn't change the number of maps |
| 3 | Receptive field | **probably not on the exam** (unconfirmed) | conceptual only, no calculation |
| 4 | **Batch normalization** | on — *"questions on batch normalization"* | the 5-step calculation; why train and test differ |
| 5 | Regularization | on | dropout, batch norm, augmentation, early stopping; add noise in training, average it out at test |
| 6 | **Dropout** | on — said explicitly | the mechanism, why it works, scaling by $p$ at test time |
| 7 | ResNet / **residual connections** | on | why deeper plain networks fail, $F(x) + x$, projection shortcut, parameter count |
| 8 | Attention and transformers | on | Q/K/V, why divide by $\sqrt{D_k}$, self vs cross attention |
| 9 | Self-attention | on | what makes it "self", the shapes, the $N \times N$ matrix |
| 10 | Multi-head attention | on | concat + $W^{(o)}$, $D_v = D/H$ |
| 11 | Transformer layers, **MLP in them** | on | attention → add & norm → MLP → add & norm; why the MLP |
| 12 | Language models, narrow sense | on | chain rule, n-gram tables, why LLMs approximate the table |
| 13 | Decoder transformers: causal LM, architecture | on | shift right + causal mask; train in parallel, generate one token at a time |
| 14 | Eigendecomposition | on — *"not deriving, not too complicated calculations"* | what it is, the symmetric case, how it relates to SVD |
| 15 | SVD, truncated SVD | on | what the parts mean; truncated SVD is the best rank-$k$ approximation |
| 16 | PCA | on — *"won't ask to derive anything"* | what it does, how it's computed, why centre the data |

**Format, in one line:** only material after Exam 1 (HW3–HW5), not cumulative; short written answers; explain, don't prove or derive; mostly no calculator; about 15–20 minutes if well prepared; one typed or handwritten cheat sheet, front and back.

## Stated in the final-review lecture (2026-11-30)

### Scope

- **Only material after Exam 1** — the content of **HW3, HW4 and HW5**.
- **Not cumulative**, unless earlier material is necessary for understanding a concept.

### Format

- **Very similar to the first exam.**
- Questions may ask you to **explain** something, but **not to prove** it.
- **"Won't ask to derive anything."** Said **under PCA**, and consistent with the no-proofs rule generally.
- **Eigendecomposition: "not deriving, and not too complicated calculations."** The linear algebra is tested by understanding and small calculations, not by heavy computation. Know what the results **are** and **why they hold** in words — the PCA derivation, the Ky Fan theorem and the reconstruction-error proof are background, not things to reproduce.
- **Every question is a short answer**; most of the time **no calculator** is needed.
- Takes about **15–20 minutes if you know every single thing very well**.
- **Cheat sheet:** one page, **front and back**, may be typed — same rule as Exam 1.

### Convolutional networks — "the most important thing is the convolution layer"

The setup he described: you are given some **input feature maps** and a **filter**, and must work out the **output**. You will be told how many input feature maps there are and their size, and must determine:

1. the **number of output feature maps**
2. their **size**, including the effect of **padding**
3. the **number of parameters** between the two layers
4. the **number of filters** and the **number of biases**

**Parameters:** compute the count for **one output slice** — every output slice has the same number, because each is calculated individually — and each output slice gets **one bias**.

**Stride:** if the question does not mention stride, **stride = 1**. It will state the stride whenever it is not 1, and you must account for padding.

#### The formulas this calls for

From [[CSCE 421 T09 — Convolutional Neural Networks|T09]] and [[Convolution]]. Input $N \times N \times C_{in}$, $K$ filters of size $F \times F$, padding $P$, stride $S$ (default 1):

$$\text{output size} = \frac{N + 2P - F}{S} + 1 \qquad \text{output depth} = K$$

$$\text{parameters per output slice} = F \times F \times C_{in} + 1 \qquad \text{total} = K\,(F \times F \times C_{in} + 1)$$

- **Number of filters = number of output feature maps = number of biases = $K$.**
- Each filter spans the **full depth** $C_{in}$ of the input — the step most often missed.
- Padding $P = (F-1)/2$ with stride 1 keeps the spatial size unchanged.
- A non-integer output size means the configuration is invalid.

Worked checks: T09's 32×32×3 input with ten 5×5 filters, stride 1, pad 2 gives **32×32×10** and $(5 \cdot 5 \cdot 3 + 1) \times 10 = 760$ parameters; [[CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization|HW3 Q1]] gives $3 \cdot 3 \cdot 3 \cdot 28 + 28 = 784$ for 28 filters of 3×3 over 3 channels.

#### Max pooling

**Max pooling has 0 parameters** — stated in this lecture. It takes the maximum over each window and has nothing to learn: no weights, **no biases**.

What carries over from [[CSCE 421 T09 — Convolutional Neural Networks|T09]] for the rest of a pooling question:

- Pooling *"operates over each activation map independently"*, so the **number of output feature maps equals the number of input feature maps** — depth is unchanged.
- The **spatial size** follows the same formula, $\frac{N + 2P - F}{S} + 1$. T09's example is a 2×2 pool with stride 2, which halves each side: a 4×4 map becomes 2×2.
- So in a layer-by-layer parameter count, **a pooling layer contributes 0** — only the conv and fully connected layers add parameters.

#### Receptive field

**Probably not on the exam — unconfirmed.** He described receptive field as *"just conceptual,"* and the student's best understanding is that **it will not be on the exam**, though they were not certain of that in the moment. Either way, **no receptive-field calculation is expected**. Kept here as background; confirm with Ji or a classmate before dropping it from the cheat sheet.

The **receptive field** of an output unit is the region of the original input that can influence it. Stacking layers grows it, so deep layers "see" a large area of the input even though each filter is small — and a stride makes every later layer grow it faster. [[CSCE 421 T09 — Convolutional Neural Networks|T09]] slides 34–37 build it up one layer at a time, with every kernel 3×3:

| Slide | Stack, input → output | Receptive field |
|---|---|---|
| 34 | k3 | **3** |
| 35 | k3, k3 | **5** |
| 36 | k3, k3, k3 (the **top** layer has stride 2) | **7** |
| 37 | k3, k3, k3 stride 2, k3 | **11** |

$$\text{RF}_L = 1 + \sum_{l=1}^{L} (F_l - 1) \prod_{i<l} S_i$$

Each layer adds $(F - 1)$ **times the product of the strides of all the layers below it**. A layer's own stride does not enlarge its own receptive field — it multiplies the growth of every layer **after** it. That is why slide 36 still reads 7, and why the next 3×3 layer on slide 37 adds $2 \times 2 = 4$, giving **11 rather than 9**. *(Layer order read from the slide layout; the formula is the standard one and reproduces all four of the deck's numbers.)*

### Data processing — "there will be questions on batch normalization"

Restated in this lecture, under the heading of data processing — which matches [[CSCE 421 T09 — Convolutional Neural Networks|T09]]'s *Data Preprocessing* / *Normalization* block, slides 54–72. This is the second time he has named it: on 2026-10-07 he promised a batch-norm question on the final. Full treatment on [[Batch Normalization]].

**The computation** — the order that avoids mistakes, from [[CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization|HW3 Q3]]:

1. **Mean per feature**, across the samples in the batch: $\mu = \frac{1}{m}\sum_i z_i$
2. **Centre:** $z_i - \mu$
3. **Variance per feature**, dividing by $m$, **not** $m-1$: $\sigma^2 = \frac{1}{m}\sum_i (z_i-\mu)^2$
4. **Normalize:** $\hat z_i = \dfrac{z_i - \mu}{\sqrt{\sigma^2 + \epsilon}}$
5. **Scale and shift**, per feature: $\tilde z_i = \gamma\,\hat z_i + \beta$

HW3's numbers: $\mu = [13, 5, 0]$, $\sigma^2 = [1, 25, 25]$, every $\hat z$ exactly $\pm 1$, then $\gamma = [1,1,1]$, $\beta = [0,-10,10]$.

**The conceptual points most likely to be asked:**

- **Train vs test** — training uses the **mini-batch's** mean and variance; testing uses a **fixed running (moving) average** collected during training. So **batch size does not affect test results** — HW3's exact wording.
- **Why** — at test time there may be a single example and no batch, and a prediction must not depend on what else it was batched with.
- **$\gamma$ and $\beta$ are learnable** — they let the network rescale, and even undo the normalization ($\gamma = \sigma$, $\beta = \mu$ recovers the input).
- **Where it goes** — after a fully connected or conv layer, **before the nonlinearity**.
- **Benefits (T09 slide 67)** — better gradient flow, higher learning rates allowed, less sensitivity to initialization, and a mild regularizing effect.
- **For conv layers** — one $\mu, \sigma, \gamma, \beta$ **per channel**, pooled over the batch and both spatial dimensions.
- **Layer norm** — the same formula but statistics **per sample across features**, so it behaves **the same at train and test**; this is what transformers use.

### Regularization

Named as a topic in this lecture. In post-Exam-1 material this is [[CSCE 421 T09 — Convolutional Neural Networks|T09]]'s regularization block, slides 73–86. Full treatment on [[Dropout]] and [[Regularization]].

**The unifying idea**, which T09 states twice:

> **Training: add some kind of randomness. Testing: average out randomness.**
> Examples: Dropout, **Batch Normalization**, Data Augmentation, DropConnect

So batch normalization counts as a regularizer too: which mini-batch an example lands in is random, so its normalized value is noisy during training.

| Method | During training | At test time |
|---|---|---|
| **Dropout** | each forward pass, **randomly set neurons to zero**; drop probability is a hyperparameter, **0.5 is common** | use **all** neurons, scaled so each unit's expected output matches training |
| **Batch normalization** | normalize with the random mini-batch's statistics | normalize with **fixed** running averages |
| **Data augmentation** | transform each training image — **horizontal flips, random crops and scales** | evaluate the plain image |
| **Early stopping** | watch training and validation curves | **stop where validation accuracy stops improving**, not at convergence |

**Dropout will be on the exam** — stated explicitly in this lecture, on top of naming regularization as a topic.

**Dropout at test time** — T09 slides 77–79, single-neuron example *(the slide equations are images; reconstructed from the standard CS231n version the deck uses)*. A neuron $a = w_1x + w_2y$, each input kept with probability $p = 0.5$. Over the four equally likely masks:

$$\mathbb{E}[a] = \tfrac14(w_1x + w_2y) + \tfrac14(w_1x) + \tfrac14(w_2y) + \tfrac14(0) = \tfrac12(w_1x + w_2y)$$

At test time every input is present, giving $w_1x + w_2y$ — **twice** the training-time expectation. So **at test time multiply the activations by the keep probability $p$** to match. ("Inverted dropout" does the scaling during training instead, dividing by $p$, so test time needs no change; the expectation matches either way.)

**Why dropout works** — the two explanations T09 gives, either of which may be asked for:

1. **Redundant representation** — any unit might vanish, so the network can't rely on one specific unit, which prevents features from co-adapting.
2. **Ensemble** — every random mask is a different sub-network sharing the same weights, so training with dropout is like training a large ensemble and averaging it.

**Weight penalty** — adding $\lambda\lVert\mathbf{w}\rVert^2$ to the loss to discourage large weights — is the [[CSCE 421 T04 — Overfitting and Regularization|T04]] form, from before Exam 1. Background only, under the "not cumulative unless necessary" rule.

[[CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization|HW3 Q4]] was exactly this comparison: LeNet with batch norm and dropout against LeNet with neither.

### ResNet and residual connections

Named as a topic in this lecture — **ResNet, and residual connections specifically.**

**Residual connections also appear in transformers** ([[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]], HW4 material), so know them beyond ResNet. Every transformer sub-layer is wrapped as $Z = \mathrm{LayerNorm}[Y(X) + X]$ — the same $F(x) + x$ addition. That is **why a transformer layer must output the same shape it takes in**, $N \times D$, and why T10 sets $D_v = D$ *"to facilitate the inclusion of residual connections."* Same rule as the projection shortcut below: you can only add two things of the same shape. Source: [[CSCE 421 T09 — Convolutional Neural Networks|T09]] slides 103–127, worked in [[CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization|HW3 Q2]]. Full treatment on [[CNN Architectures]].

**The problem.** Stacking more layers on a plain CNN made it **worse**: the 56-layer network had higher error than the 20-layer one — on **training** error as well as test. So it is **not overfitting**; it is an **optimization** failure. A deeper network could in principle copy the shallower one by making its extra layers the identity, but gradient descent fails to find that.

**The fix — residual learning.** *"Use network layers to fit a residual mapping instead of directly trying to fit a desired underlying mapping."* A residual block outputs

$$F(x) + x$$

with $x$ carried around the block on an **identity shortcut** (skip connection). Two reasons it works:

1. If a block should do nothing, it only needs to learn $F(x) = 0$ — far easier than learning the identity through several nonlinear layers.
2. The shortcut gives the gradient a direct path backward, so it does not vanish through many layers.

ImageNet ResNets are 34, 50, 101 or 152 layers deep; ResNet-50 and deeper use a **bottleneck** block (1×1 convolutions to shrink and restore the channel count, as in GoogLeNet).

**When shapes don't match — the projection shortcut.** $F(x) + x$ needs both terms to be the same shape. If the block changes the number of channels or downsamples, the shortcut becomes a **1×1 convolution with matching stride**. HW3 Q2: a block going from 128 to 256 channels with stride 2 needs **256 filters of size 1×1×128, stride 2** on the skip path.

**Parameter count for a block** — HW3 Q2, ignoring biases. Each conv layer costs $F \times F \times C_{in} \times C_{out}$:

```
  3 x 3 x 128 x 256   first conv            =  294,912
+ 3 x 3 x 256 x 256   second conv           =  589,824
+ 1 x 1 x 128 x 256   projection shortcut   =   32,768
                                              ---------
                                                917,504
```

This is the same per-slice parameter rule from the convolution-layer questions, applied to every layer in the block. An identity shortcut contributes **0** parameters.

**Keep the shortcut a pure identity** (He et al., 2016, on ResNet-110): $h(x) = x$ gave **6.6%** error, $h(x) = 0.5x$ gave **12.4%**, and a gated shortcut **8.7%** — *"don't block signal."* Scaling by 0.5 shrinks the signal at every one of 110 blocks. Moving batch norm and ReLU *before* each weight layer (**pre-activation**) kept the shortcut path clean and allowed **1001-layer** networks — the same idea transformers use as pre-normalization.

### Attention and transformers

Named as a topic in this lecture. Source: [[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]], worked in [[CSCE 421 HW4 Solutions — Language Models, Causal Masking, GPT|HW4]]. Full treatment on [[Attention Mechanism]] and [[Transformers]].

**Why attention.** *"In a standard neural network, the weights are fixed once the network is trained. Attention uses weights whose values depend on the specific input data."* The motivating example is the word *bank* in "swam across the river to … the other bank" versus "get cash from the bank": which other words matter depends on the sentence.

**Attention coefficients.** Each output is a weighted average of all the inputs:

$$y_n = \sum_{m=1}^{N} a_{nm}\,x_m, \qquad a_{nm} \ge 0, \quad \sum_m a_{nm} = 1, \qquad \mathbf{a}_n = \mathrm{Softmax}\big([x_n^Tx_1, \dots, x_n^Tx_N]\big)$$

**Q, K, V and the full formula:**

$$Q = XW^{(q)}, \quad K = XW^{(k)}, \quad V = XW^{(v)}, \qquad Y = \mathrm{Softmax}\!\left[\frac{QK^T}{\sqrt{D_k}}\right]V$$

The softmax normalizes **each row** separately. $W^{(q)}, W^{(k)}, W^{(v)}$ are the only learnable parameters — without them, $Y = \mathrm{Softmax}[XX^T]X$ *"has no capacity to learn."*

**Why divide by $\sqrt{D_k}$.** If query and key entries are independent with mean 0 and variance 1, their dot product has **variance $D_k$**. Large dot products saturate the softmax, where its gradient $p_i(\delta_{ij} - p_j)$ becomes tiny. Dividing by the standard deviation $\sqrt{D_k}$ brings the variance back to 1.

**Self vs cross attention.** Self-attention takes Q, K and V all from the same sequence. Cross-attention takes **queries from the sequence being generated** and **keys and values from the encoder's output** $Z$ — this is how a translator conditions on its input.

#### Self-attention — named specifically

**What makes it "self".** Queries, keys **and** values all come from the **same** sequence $X$: *"we are using the same sequence to determine the queries, keys, and values."* Every token attends to every token of its own sequence, itself included.

**Two versions in T10** (slides 9–10):

| Version | Formula | Learnable? |
|---|---|---|
| Without parameters | $Y = \mathrm{Softmax}[XX^T]\,X$ | **No** — *"the transformation is fixed and has no capacity to learn"* |
| With parameters | $Q = XW^{(q)}$, $K = XW^{(k)}$, $V = XW^{(v)}$, then $Y = \mathrm{Softmax}\big[QK^T/\sqrt{D_k}\big]V$ | **Yes** — through $W^{(q)}, W^{(k)}, W^{(v)}$ |

**Shapes, for $N$ tokens of dimension $D$:**

```
X           N x D
Q, K        N x Dk          (W_q, W_k are D x Dk)
V           N x Dv          (W_v is D x Dv)
Q K^T       N x N           <- one score for every pair of tokens
softmax     N x N           <- row n = how much token n attends to each token
Y           N x Dv          (Dv = D keeps the shape, so a residual connection works)
```

The $N \times N$ attention matrix is the thing to remember. It is why cost grows with the **square** of the sequence length, and its rows are the attention coefficients $a_{nm}$ — each row non-negative and summing to 1.

**Parameter count for one self-attention head** *(derived from T10's definitions, no biases):* $D \times D_k$ for $W^{(q)}$, the same for $W^{(k)}$, and $D \times D_v$ for $W^{(v)}$, for a total of $D(2D_k + D_v)$. Like a convolution layer, **the count does not depend on $N$** — the same weights are applied to every token, which is what lets one transformer handle sequences of any length.

**Self vs cross, in one line:** self-attention takes Q, K, V from one sequence; cross-attention takes Q from the decoder and K, V from the encoder.

#### Multi-head attention — named specifically

**The formulas** (T10 slide 13):

$$H_h = \mathrm{Attention}(Q_h, K_h, V_h), \qquad Q_h = XW^{(q)}_h,\;\; K_h = XW^{(k)}_h,\;\; V_h = XW^{(v)}_h, \qquad h = 1,\dots,H$$

$$Y(X) = \mathrm{Concat}[H_1, \dots, H_H]\; W^{(o)}$$

Each head has **its own** query, key and value matrices and runs ordinary scaled dot-product self-attention. The heads are **concatenated** side by side, then mixed by one output matrix $W^{(o)}$.

**Shapes** (slide 14):

```
each head H_h          N x Dv
concat of H heads      N x (H * Dv)
W_o                    (H * Dv) x D
Y                      N x D        <- same shape as X, so the residual connection works
```

> *"Typically $D_v$ is chosen to be equal to $D/H$ so that the resulting concatenated matrix has dimension $N \times D$."*

**Why more than one head** *(standard explanation; the slides give the mechanism, not the motivation)*: one head computes one set of attention weights, so one notion of which tokens are relevant to which. Several heads can track several relationships at once — for example one following grammatical structure while another follows what a pronoun refers to — and $W^{(o)}$ combines them.

**It costs about the same as a single head** *(derived from T10's definitions)*. With $D_k = D_v = D/H$, each head has $D(2D_k + D_v) = 3D^2/H$ parameters, so $H$ heads have $3D^2$ in total, plus $D \times D$ for $W^{(o)}$:

$$\text{multi-head parameters} = 3D^2 + D^2 = 4D^2, \qquad \text{for any } H$$

**The heads split the dimension rather than multiplying it.** More heads mean more, smaller heads, not more parameters — and like every layer in a transformer, the count does not depend on the sequence length $N$.

#### Transformer layers — named specifically

Source: T10 slides 15–17. A transformer is **a stack of identical layers**, each mapping an $N \times D$ matrix to an $N \times D$ matrix: $\tilde X = \mathrm{TransformerLayer}[X]$. Keeping the shape fixed is what lets layers stack and lets every residual connection add.

**One layer, as the slide draws it:**

```
X  ->  multi-head self-attention  ->  add & norm  ->  MLP  ->  add & norm  ->  X~
       (mix ACROSS positions)        (residual       (transform EACH      (residual
                                      + LayerNorm)    position alone)      + LayerNorm)
```

**The MLP in the transformer layer — named specifically.** T10 slide 16.

*Why it is there.* Attention alone is limited: *"the output vectors are constrained to lie in the subspace spanned by the input vectors and this limits the expressive capabilities of the attention layer."* Each attention output is a weighted **average** of the value vectors, so no amount of attention can produce a vector outside their span. The MLP is a nonlinear map that can, which *"enhance[s] the flexibility."*

*What it is.* *"A standard nonlinear neural network with $D$ inputs and $D$ outputs — for example a two-layer fully connected network with ReLU hidden units."* Written out *(standard form; the slide gives it in words)*, for one token's vector $z$ with hidden width $D_{ff}$:

$$\mathrm{MLP}(z) = W_2\,\mathrm{ReLU}(W_1 z + b_1) + b_2, \qquad W_1: D_{ff} \times D, \quad W_2: D \times D_{ff}$$

*How it is applied.* **The same network is applied to every token separately** — *"the same shared network is applied to each of the output vectors, corresponding to the rows of $Z$."* Tokens do not interact inside the MLP; all mixing between tokens happens in attention. Because the MLP sees one row at a time with shared weights, it *"preserve[s] the ability of the transformer to process sequences of variable length."*

*What wraps it.* Like attention, it gets a **residual connection and layer normalization**: $\tilde X = \mathrm{LayerNorm}[\mathrm{MLP}(Z) + Z]$ in post-norm form.

*Parameters* *(derived)*: $2 \cdot D \cdot D_{ff}$ weights plus $D_{ff} + D$ biases — independent of $N$, since one network is shared by all positions.

**The two sub-layers do different jobs:** attention **mixes information between positions**, and the MLP **transforms each position on its own**. Neither alone is enough.

**Post-norm form** (normalize after adding the residual), two sub-layers each with a residual connection and layer normalization:

$$Z = \mathrm{LayerNorm}[Y(X) + X], \qquad \tilde X = \mathrm{LayerNorm}[\mathrm{MLP}(Z) + Z]$$

**Pre-norm form** (normalize the input to each sub-layer, then add the residual), which the slides also give:

$$Z = Y(\mathrm{LayerNorm}[X]) + X, \qquad \tilde X = \mathrm{MLP}[Z'] + Z, \quad Z' = \mathrm{LayerNorm}[Z]$$

Pre-norm leaves the **residual path a pure addition**, with nothing normalizing it. That is the same lesson as ResNet's identity-mapping study (pre-activation, *"don't block signal"*), and T09 slide 127 points to exactly this connection.

**Parameters in one layer** *(derived; T10 doesn't fix the MLP's hidden width, so call it $D_{ff}$)*: multi-head attention $4D^2$, plus the MLP $D \cdot D_{ff} + D_{ff} \cdot D$ weights and $D_{ff} + D$ biases, plus $2D$ for each LayerNorm's $\gamma$ and $\beta$. None of it depends on $N$.

Three "why" questions to be ready for:

- **Why the MLP?** Attention outputs are weighted averages, so they **stay in the span of the inputs**. The MLP — a 2-layer ReLU network, the **same one applied to every position** — is what breaks out of that span.
- **Why LayerNorm and not BatchNorm?** Layer norm uses statistics **per sample**, so it **behaves the same at train and test** and doesn't depend on batch size or sequence length.
- **Why positional encoding?** Attention is **permutation equivariant**: shuffle the input tokens and the output shuffles the same way, so word order is invisible. "The food was **bad, not good**" and "**good, not bad**" would look identical. A position vector is added to each token.

**Three architectures.**

| Type | Example | Key mechanism |
|---|---|---|
| **Decoder only** | GPT | autoregressive; **causal mask**; can generate |
| **Encoder only** | BERT | masks **~15%** of tokens and predicts them; **bidirectional**; **cannot generate** |
| **Encoder–decoder** | translation | **cross-attention** from decoder to encoder output |

**The causal mask (HW4).** Added to the attention scores before the softmax:

$$M = \begin{bmatrix} 0 & -\infty & -\infty & -\infty \\ 0 & 0 & -\infty & -\infty \\ 0 & 0 & 0 & -\infty \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

Since $e^{-\infty} = 0$, every weight on a **future** position becomes 0 and each row still sums to 1.

- **Training is parallel** — with **teacher forcing** the true previous tokens are already in the input, so the loss at every position comes from one forward pass.
- **Generation is sequential** — each new token must be generated before the next can depend on it.
- **Without the mask** — **target leakage**: a position can see the token it's supposed to predict, so training loss looks artificially good and generation fails.

**Sampling during generation.** **greedy** takes the top token each step, and that is not the same as the most probable sequence; **beam search** keeps the $B$ best partial sequences; **temperature** $T$ divides the logits before the softmax — $T \to 0$ is greedy, $T = 1$ leaves the distribution unchanged, $T \to \infty$ is uniform.

### Language models — narrow sense

Named as a topic in this lecture. Source: [[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]] slides 19–20, worked in [[CSCE 421 HW4 Solutions — Language Models, Causal Masking, GPT|HW4 Q1]]. Full treatment on [[Large Language Models]].

**The definition.** *"Language models learn the **joint distribution** $p(x_1, \dots, x_N)$ of an ordered sequence of vectors, such as words (or tokens)."*

**Factorize it with the chain rule** — exact, no assumption made yet:

$$p(x_1, \dots, x_N) = \prod_{n=1}^{N} p(x_n \mid x_1, \dots, x_{n-1})$$

**The problem.** Each factor could be a table estimated by frequency counts, but *"the size of these tables grows exponentially with the length of the sequence."*

**The n-gram fix — truncate the history.** Assume each word depends only on the $L$ most recent words:

| $L$ | Model | Factorization |
|---|---|---|
| 0 | unigram | $\prod_n p(x_n)$ — every word independent |
| 1 | **bi-gram** | $p(x_1)\prod_{n\ge2} p(x_n \mid x_{n-1})$ |
| 2 | **tri-gram** | $p(x_1)\,p(x_2 \mid x_1)\prod_{n\ge3} p(x_n \mid x_{n-1}, x_{n-2})$ |
| $n-1$ | **n-gram** | condition on the previous $n-1$ words |

The tri-gram row is written out on the slide. The table **still grows exponentially in $L$**.

**How big — the count from HW4 Q1.** With vocabulary size $V$, an n-gram model has $V^{n-1}$ possible contexts, each needing $V-1$ free probabilities (the last is fixed because they sum to 1):

$$\text{independent entries} = (V-1)\,V^{n-1}, \qquad \text{all entries} = V^{n}$$

**The punchline (slide 20).** *"A 3,001-gram model (like ChatGPT) learns to predict the next word given the previous 3,000 words"* — that would need $|V|^{3000}$ conditional distributions, *"with many zeros."* So:

> **LLMs compress/approximate this gigantic table with a function.** Although LLMs have billions of parameters, they are **small compared to the size of the table**.
>
> LLMs look at everything we say as **a prompt to be completed**.

*(Slide 20 prints $|V| = 5k$ but $50{,}000^{3{,}000}$ — the two numbers don't match; one is a typo on the slide. The argument holds either way.)*

### Decoder transformers — causal language modeling and the decoder architecture

Named as topics in this lecture. Source: [[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]] slides 22–27, with the mask worked in [[CSCE 421 HW4 Solutions — Language Models, Causal Masking, GPT|HW4 Q2]].

**What a decoder transformer is** (slide 22). The **GPT** family — *generative pretrained transformer*. It is an **autoregressive** model: each conditional $p(x_n \mid x_1, \dots, x_{n-1})$ from the narrow-sense language model above is computed by a transformer. Feed in the first $n-1$ tokens and the output is a distribution over token $n$. Sample from it, append the sample, and feed the longer sequence back in to get token $n+1$.

#### The decoder architecture (slides 23 and 26)

Slide 26 is a diagram only. The pipeline below is assembled from the text of slides 22–25:

```
tokens x_1 ... x_N
   -> embedding  +  positional encoding            (N x D)
   -> stack of transformer layers with CAUSAL
      (masked) self-attention, each:
        masked multi-head self-attention -> add & norm -> MLP -> add & norm
   -> X~                                            (N x D)
   -> linear layer W_p                              (D x K, K = vocabulary size)
   -> softmax over the vocabulary, at every position
   -> row n = predicted distribution of the NEXT token
```

The output step, exactly as slide 23 gives it:

$$Y = \mathrm{Softmax}\big[\tilde X\,W^{(p)}\big], \qquad W^{(p)} \in \mathbb{R}^{D \times K}$$

*"Each output needs to represent a distribution over the dictionary with dimensionality $K$, whereas the tokens have a dimensionality of $D$"* — hence the $D \to K$ projection. *"Each softmax output unit has an associated **cross-entropy** error function,"* so training is **next-token classification** with $K$ classes at every position: the softmax regression of T03, applied $N$ times.

#### Causal language modeling (slides 24–25)

**Self-supervised training** (slide 24). The model trains on *"a large corpus of unlabeled natural language"* — the next word is the label, so no annotation is needed. For efficiency the whole sequence is processed at once, and *"each token acts both as a target value for the sequence of previous tokens and as an input value for subsequent tokens."* With "I swam across the river…":

```
input  "I swam across"          ->  target "the"
input  "I swam across the"      ->  target "river"
...                                 all in ONE forward pass
```

The catch: *"ensure that the network is not able to 'cheat' by looking ahead in the sequence."*

**The two mechanisms that stop cheating** (slide 25):

1. **Shift the input right by one.** Input $x_n$ lines up with output $y_{n+1}$, the predicted probability of $x_{n+1}$, whose target is $x_{n+1}$. Each position predicts the **next** token, never its own.
2. **Causal (masked) attention.** *"Set to zero all of the attention weights that correspond to a token attending to any later token, and then normalize the remaining elements."* In practice this is the additive mask $M$ shown above — $0$ on and below the diagonal, $-\infty$ above it — added before the softmax.

**Why masking attention is enough.** Slide 25: *"tokens interact only via attention weights."* The MLP and LayerNorm work on each token separately, so once attention can't look ahead, **no part of the layer can**.

**Training vs generation** (slide 27):

| | Training | Generation |
|---|---|---|
| Next token | **given** (teacher forcing) | must be **sampled** from the predicted distribution |
| Problem type | multi-class prediction with cross-entropy | sample, append, repeat |
| Parallel? | **yes** — all positions in one pass | **no** — one token at a time |

**The risk:** *"during the learning phase the model is trained on a human-generated input sequence, whereas when it is running generatively the input sequence is itself generated from the model,"* so it *"can drift away from the distribution of sequences seen during training."*

### Eigendecomposition

Named as a topic in this lecture — **"but not deriving, and not too complicated calculations."** Expect to state what a decomposition is, what its parts mean, and when it applies, plus small hand calculations at most. Source: [[CSCE 421 T11 — Principal Component Analysis and Autoencoders|T11]] slides 7–9 and notes §2. Full treatment on [[Eigendecomposition]]. Placed before SVD here because SVD is defined in terms of it.

**Orthogonal matrices first** (slide 7). $Q$ is orthogonal when its columns are orthonormal:

$$Q^TQ = QQ^T = I \quad\Longrightarrow\quad Q^{-1} = Q^T$$

so the inverse is just the transpose. The subtle point, which PCA's reconstruction relies on: for only **some** of the columns, $Q_1 = [q_1, \dots, q_i]$,

$$Q_1^TQ_1 = I \qquad\text{but}\qquad Q_1Q_1^T \ne I$$

$Q_1Q_1^T$ is the **projection onto the subspace those columns span** — this is the $GG^T$ in PCA's reconstruction $GG^T\tilde X$.

**Eigendecomposition** (slide 8). A square $n \times n$ matrix with $n$ linearly independent eigenvectors factors as

$$S = Q\Lambda Q^{-1}$$

with the eigenvectors as the columns of $Q$ and the eigenvalues on the diagonal of $\Lambda$. **Only diagonalizable matrices** can be factored this way.

**The symmetric case — the one that matters.** If $S = S^T$, its eigenvectors are **orthogonal**, so $Q$ is an orthogonal matrix and

$$S = Q\Lambda Q^T$$

All eigenvalues are **real**, and the eigenvectors can be chosen **orthonormal**.

**Spectral form** (slide 9) — a sum of rank-1 projections, like the SVD's rank-1 sum:

$$S = \lambda_1 q_1q_1^T + \lambda_2 q_2q_2^T + \cdots = \lambda_1P_1 + \lambda_2P_2 + \cdots, \qquad \sum_i P_i = I, \quad P_iP_j = 0 \;(i \ne j)$$

So a symmetric matrix splits space into orthogonal directions and scales each one by its eigenvalue.

**Why PCA needs it.** The covariance matrix $C$ is **symmetric** (a sum of outer products $vv^T$) and **positive semi-definite**. So it has an orthonormal set of eigenvectors with **non-negative** eigenvalues, and each eigenvalue is **the variance of the data along that eigenvector**. Ranking eigenvalues ranks directions by variance, which is exactly what PCA does. And because $C$ is symmetric PSD, its eigendecomposition and SVD **coincide**.

| | Eigendecomposition | SVD |
|---|---|---|
| Applies to | square, diagonalizable matrices | **any** matrix, rectangular included |
| Bases | one, used on both sides ($Q$, $Q^T$) | two independent ones ($U$, $V$) |
| Diagonal values | eigenvalues — **can be negative** | singular values — **$\ge 0$, sorted** |
| Coincide when | the matrix is **symmetric and positive semi-definite** | |

### SVD and truncated SVD

Named as topics in this lecture. Source: [[CSCE 421 T11 — Principal Component Analysis and Autoencoders|T11]] slides 10–15 and the [[CSCE 421 T11 Notes — Principal Component Analysis and Autoencoders|T11 notes]] §3. Full treatment on [[Singular Value Decomposition]]. *That SVD is on the final also suggests HW5 covers T11 (PCA and autoencoders) — inference.*

**SVD.** **Any** real $m \times n$ matrix — rectangular included — factors as

$$R = U\tilde\Sigma V^T, \qquad U^TU = I_m, \quad V^TV = I_n, \qquad \sigma_1 \ge \sigma_2 \ge \cdots \ge \sigma_n \ge 0$$

- $U$ ($m \times m$, orthogonal): **left-singular vectors** = eigenvectors of $RR^T$
- $V$ ($n \times n$, orthogonal): **right-singular vectors** = eigenvectors of $R^TR$
- $\tilde\Sigma$ ($m \times n$, diagonal): the **singular values**, non-negative and **sorted largest first**; they are the square roots of the eigenvalues of $R^TR$
- **Rank = number of nonzero singular values.** If $\mathrm{rank}(R) = r$, then $\sigma_{r+1} = \cdots = 0$.

**As a sum of rank-1 pieces** (compact SVD, slide 14):

$$R = \sum_{i=1}^{r} \sigma_i\, u_i v_i^T$$

Each $u_iv_i^T$ is rank 1, and the pieces come **ordered by importance** $\sigma_i$ — which is what makes truncation meaningful.

**Truncated SVD** (slide 15). Keep only the $k$ largest:

$$R_k = U_k\Sigma_kV_k^T = \sum_{i=1}^{k}\sigma_i u_i v_i^T$$

It is **the best possible rank-$k$ approximation**, in two norms at once:

$$\min_{\mathrm{rank}(B)\le k}\lVert R-B\rVert_F = \lVert R-R_k\rVert_F = \sqrt{\sum_{i=k+1}^{n}\sigma_i^2}, \qquad \min_{\mathrm{rank}(B)\le k}\lVert R-B\rVert_2 = \lVert R-R_k\rVert_2 = \sigma_{k+1}$$

The Frobenius error adds up **every** discarded singular value; the spectral error is just the **largest** one discarded. Same $R_k$, different accounting — the slide notes *"the difference in terms of approximation errors when different matrix norms are used."*

**Why it matters for PCA.** PCA's projection, applied to the centered data, *is* the truncated SVD — that is the whole proof that PCA minimizes reconstruction error. Computing PCA through the SVD of $\tilde X$ also avoids ever forming the $p \times p$ covariance matrix.

**Slide 13's three explain-questions** — the kind of short "explain, don't prove" item this exam favours:

1. **When are SVD and eigendecomposition the same?** When $R$ is **symmetric** *and* **positive semi-definite**. Symmetric gives orthogonal eigenvectors; PSD makes every eigenvalue $\ge 0$.
2. **Why can eigenvalues be negative but singular values can't?** SVD has **two independent bases**, so a minus sign can be moved into a singular vector: $\sigma u v^T = (-\sigma)(-u)v^T$. Eigendecomposition uses one basis on both sides, so a negative eigenvalue (a real reversal of direction) has nowhere to go.
3. **Why don't the sign and sorting requirements cost generality?** Flip a sign into $u_i$, then reorder the columns — the same matrix results. This is notes exercise 6.1: eigenvalues $(3, 1, -2)$ become singular values $(3, 2, 1)$.

### PCA — "won't ask to derive anything"

Named as a topic in this lecture, with the explicit note that **no derivation will be asked**. Source: [[CSCE 421 T11 — Principal Component Analysis and Autoencoders|T11]] slides 16–27. Full treatment on [[Principal Component Analysis]]. Know the **results and the reasons**, not the derivation.

**What it is** (slide 16):

- A procedure for **feature (dimensionality) reduction**.
- **Feature reduction ≠ feature selection.** Selection keeps a **subset** of the original features. Reduction **still uses all of them**, combined into fewer new ones.
- The goal is to project to a lower-dimensional space with **maximal variance** and **minimum reconstruction error** — and the same projection achieves both.
- **Unsupervised: it needs no labels.**

**The answer, without the derivation:**

- The projection directions are the **eigenvectors of the covariance matrix** $C = \frac1n\sum_i (x_i - \bar x)(x_i - \bar x)^T$ with the **$k$ largest eigenvalues**. The variance kept is $\lambda_1 + \cdots + \lambda_k$.
- The directions must be **orthonormal**, $A^TA = I_k$ — otherwise they would all collapse onto the single highest-variance direction.
- **Solutions are not unique.** Any rotation of the chosen directions by an orthogonal matrix $Q$ works equally well.

**How to compute it** (slides 22–23):

```
X (p x n)  ->  centre: X~ = X - mean   ->  SVD: X~ = U Σ V^T
           ->  G = first k columns of U   (p x k)
           ->  Z = G^T X~                 (k x n)    row k of Z = k-th principal component
```

**Why use the SVD instead of the covariance matrix:** $C$ is $p \times p$ — *"very costly"* when $p$ is large, with *"known computational problems"* when $p \gg n$. The left-singular vectors of $\tilde X$ already are the eigenvectors of $C$, sorted.

**Why centre first** (slide 24): maximum variance comes out the same either way, but **minimum reconstruction error only holds for centred data**. Without centring, part of the measured "error" is just the mean being reconstructed. Common practice: always centre.

**Reconstruction:** $\check X = GG^T\tilde X$, which *is* the truncated SVD, so it is the best rank-$k$ approximation. The error is $\sqrt{\sum_{i>k}\sigma_i^2}$ in Frobenius norm and $\sigma_{k+1}$ in spectral norm.

**PCA as an autoencoder** (slides 28–31): an encoder $W^TX$ and decoder $WW^TX$ trained with mean squared error reach their optimum at $W = G$. So **PCA is a linear autoencoder — one layer, linear, shared weights, no bias.** Gradient descent reaches the same minimum error, but $W$ may differ from $G$ by an orthogonal matrix.

## Stated earlier in the semester

| Item | What was said | When |
|---|---|---|
| **[[Batch Normalization]]** | A question **is promised on the final** — explicitly **not** on the midterm | 2026-10-07 |
| Answer format | A question will ask you to **calculate** the cross-entropy loss; **writing the formula alone earns zero credit** — carry it through to a number | 2026-09-09 |
| Question style | Exams are **written response**, not multiple choice *(reported by the student)* | 2026-10-08 |

**Model answer for the batch-norm question:** [[CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization|HW3 Q3]] works a full example — mean and variance per feature across the batch, variance divided by $m$ not $m-1$, normalize, then scale and shift by $\gamma$ and $\beta$ — and states the train/test asymmetry: minibatch statistics while training, fixed running averages at test, so batch size does not affect test results.

## Scope

**Excluded:** [[CSCE 421 T09 — Convolutional Neural Networks|T09]] slides 46, 47 and 48 are printed *"Optional for CSCE 421"*.

**Mapping the homeworks to decks** *(inference, not stated by Ji)*: HW3 covers [[CSCE 421 T09 — Convolutional Neural Networks|T09]] (with [[CSCE 421 T08 — Convolution|T08]] behind it) and HW4 covers [[CSCE 421 T10 — Attention, Transformers, and Large Language Models|T10]]. HW5 is not yet in this base, but the lecture's eigendecomposition, SVD and PCA themes point to [[CSCE 421 T11 — Principal Component Analysis and Autoencoders|T11]] as its deck.

**Flagged earlier in lecture** — given before the midterm/final split was known. Both are T02/T03 material, from before Exam 1, so by the 2026-11-30 scope they are **Exam 1 material, not final material** *(inference)*:

- [[CSCE 421 T02 — Logistic Regression for Binary Classification|T02]] slide 9/30, *Predict Probabilities* — the hypothesis $h(\mathbf{x}) = \theta(\mathbf{w}^T\mathbf{x})$
- [[CSCE 421 T03 — Logistic Regression: From Binary to Multi-Class|T03]] slide 9/20, *A Neural Network View* — cross-entropy as $-\sum_i P_i \log Q_i$

## See Also

- [[CSCE 421]]
- [[Batch Normalization]]
- [[Cross-Entropy Loss]]
- [[CSCE 421 HW3 Solutions — Convolution, ResNet, Batch Normalization]]
