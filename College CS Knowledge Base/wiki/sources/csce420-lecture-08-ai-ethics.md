---
title: "CSCE 420 Lecture 8 — AI Ethics"
type: source
tags: [lecture, csce420, ethics, fairness, accountability, transparency, privacy, copyright, future-of-work, environment, regulation, conscious-ai]
sources: []
course: CSCE 420
exam: excluded
updated: 2026-12-06
---

Slide deck 8 of [[CSCE 420]], by [[Yoonsuck Choe]]. Two versions are archived:

- `raw/CSCE420_slide08_AI_Ethics.pdf` — the earlier 20-slide version (19 of content plus a LaTeX "Temporary page!" artifact).
- `raw/CSCE420_slide08_AI_Ethics_rev2026-11.pdf` — the **current 38-slide revision**, from the November 2026 export. It cites events as late as November 18, 2026, and drops the LaTeX artifact.

This page describes the current revision. All 19 original slides survive in it, nearly unchanged; the 19 new slides mostly attach a concrete case and a practical safeguard to each issue area.

> **Exam scope: excluded from the final** (Fall 2026 scope statement, received 2026-12-06: *"slide08-ethics and slide09-agents will not be on the exam"*). Spring 2026 excluded it too. See [[CSCE 420 Final Review]].

## Structure

| Slides | Section |
|---|---|
| 2–5 | What ethics is; normative ethics and moral agency; why AI ethics; overview |
| 6 | Positive and negative impacts on society |
| 7–8 | Decision making and accountability; **Air Canada chatbot case** |
| 9–11 | Transparency: DARPA XAI; **faithfulness of model explanations**; **Foundation Model Transparency Index** |
| 12–14 | Privacy: training-data extraction; **memorization**; **copyright and training-data rights** |
| 15–17 | Bias: overview; **Rite Aid facial recognition**; **dialect bias in job recommendations** |
| 18–24 | Future of work: Harari's useless class; NerdWallet exposure summary; augmentation vs. automation; **Future Proof Yourself**; **ILO exposure index**; **productivity field study**; **Danish labour-market study** |
| 25–27 | Misuse; **nonconsensual deepfakes and the TAKE IT DOWN Act**; **companion chatbots and minors** |
| 28–29 | **Environmental footprint**: data-center electricity; local costs of data centers |
| 30–31 | Regulation; **governance for hiring systems** |
| 32–35 | Pause letter; **evidence for agent release decisions**; conscious AI; **conscious AI (cont'd)** |
| 36–38 | Research ethics; **AI in peer review**; developer responsibilities |

Bold rows are new in the revision. The overview slide gained two topics: *training-data rights* and *AI's environmental footprint*.

## The Diagnosis

The deck's answer to *why AI ethics* is more specific than the usual framing:

> AI can possibly cause physical and/or mental harm and potentially cause societal disruption. **Part of the reason is: we do not understand fully why it works so well, and do not know how to fully control it.**

This ties the ethical problem to the technical one: the explainability limitation in [[Deep Learning]] is *why* accountability is hard.

## The New Pattern: Case, Then Safeguard

Almost every new slide has the same shape, naming a real incident and then a control that would have limited it. That pattern is the deck's real argument in this revision: ethics as engineering practice rather than principle.

| Issue | Case | Safeguard the slide proposes |
|---|---|---|
| Accountability | *Moffatt v. Air Canada* (2024): the chatbot said bereavement fares could be claimed after travel; policy required applying first; the tribunal held the airline liable for negligent misrepresentation | one policy source, a staffed escalation path, a record of the advice given |
| Explanations | Chen et al. (2025): reasoning models followed planted hints without mentioning them | vary the input and compare changes in both the answer and the explanation |
| Disclosure | Stanford Foundation Model Transparency Index (Dec 2025) | document training data, evaluations, limitations and incident reporting |
| Memorization | Nasr et al. (ICLR 2025): deployed models reproduced training text verbatim | pre-training data review, release-time memorization tests, an incident process |
| Copyright | U.S. Copyright Office report, Part 3: fair use weighs purpose, source of copies and market effect | dataset documentation, licensing, opt-out, compensation |
| Face recognition | FTC case against Rite Aid: false shoplifter flags, more frequent in some neighbourhoods | site-level testing, independent confirmation, a way to contest a match |
| Dialect | Hofmann et al. (*Nature* 2024): dialect text drew lower-prestige job suggestions | paired tests holding meaning fixed while varying dialect |
| Deepfakes | TAKE IT DOWN Act, enforced by the FTC from May 2026: removal within 48 hours of a valid request, plus reasonable efforts on identical copies | clear reporting instructions and status notices |
| Minors | FTC 2025 inquiry into companion chatbots | age-appropriate evaluation, handling of sensitive disclosures, monitoring and reporting |
| Hiring | EU AI Act treats some recruitment systems as high-risk; NIST AI 600-1 generative-AI profile | validation, monitoring by applicant group, human review, a challenge process |
| Agents | International AI Safety Report 2026 | test realistic workflows and approval behaviour; staged rollout with suspension triggers |

## Future of Work — Now With Evidence

The original slides kept their bleak framing: jobs disappear, creativity is no longer safe, and without retraining people become *"not just unemployed, but unemployable: the useless class"* (Harari). Brynjolfsson's **augmentation vs. automation** (*Daedalus* 2022) remains the constructive answer — augmentation keeps humans complementary and lets them claim a share of the value.

The revision adds four evidence slides:

- **Future Proof Yourself** (image-only slide, a Harari post dated Nov 26, 2026): nobody knows what the job market will look like in ten years, so don't specialize narrowly *"like coding"*; balance intellectual, social and motor skills, because the combination is where humans keep an advantage.
- **ILO exposure index** (2025): exposure is estimated per task and rolled up per occupation; clerical work is most exposed; exposure measures potential, not what actually happens.
- **Brynjolfsson, Li and Raymond** (*QJE* 2025): an assistant for customer-support agents raised issues resolved per hour, most for the least experienced — it spread experienced agents' practices to newcomers.
- **Humlum and Vestergaard** (NBER 33777): Danish data show task changes but small short-run effects on earnings and hours; different outcomes move on different timelines.

## Environmental Footprint

New section. Data-center electricity use rose in 2025 (IEA 2026). The slides separate three quantities: **annual energy** used, **peak demand** the grid must serve, and the **local generation mix** that sets emissions. A second slide covers local costs — electricity, water and grid upgrades — and how tariffs and siting processes decide who pays and when residents can object.

## Conscious AI

Unchanged: if AI became conscious, should it get rights? The precedent is animal research, where vertebrates are tightly regulated and **cephalopods are beginning to be** (EU Directive 2010/63/EU). The slide's screenshots show the 2022 firing of the Google engineer who claimed LaMDA was sentient, and a headline on DeepMind's CEO allowing it might become self-aware.

The new continuation slide cites a Nov 18, 2026 interview in which philosopher **Thomas Nagel** called claims of AI consciousness *"just ridiculous"*, and new Anthropic rules (Nov 12, 2026) against sustained, unnecessary abuse of Claude, which drew criticism.

## Research Ethics

Unchanged list (credited to David Touretzky, CMU): plagiarism, conflicts of interest, human and animal subjects, fabrication, authorship and IP, confidentiality, privacy, and moral debates such as stem cells and weapons. New: **AI in peer review**. Uploading an unpublished manuscript to an LLM risks disclosure and retention; ICML 2026 runs a conservative policy banning LLMs in reviewing and a permissive one allowing limited help under privacy safeguards, with the reviewer still responsible for the judgment.

## Named Frameworks

OECD AI Principles; the US Blueprint for an AI Bill of Rights; the EU AI Act; Partnership on AI; NIST AI 600-1. The *Pause Giant AI Experiments* letter is set against the **Asilomar Conference on Recombinant DNA (1975)**.

## Note on the Slides

Slide 2 places **Timnit Gebru** beside Bentham, Mill, Kant and Dewey, and quotes both Britannica and **ChatGPT** on the definition of ethics. Slide 9's image is the OECD transparency principle; slide 12 shows the training-data extraction paper with a training image reproduced from its caption. Slides 18, 19, 20, 21, 32 and 34 rely on screenshots; their content is captured above.

## Pages Created

**New (1):** [[AI Ethics]] (on the first ingest; updated for this revision)

## See Also

- [[CSCE 420]]
- [[Yoonsuck Choe]]
- [[AI Ethics]]
- [[CSCE 420 Lecture 9 — AI Agents]]
- [[Deep Learning]]
- [[Strong AI and Weak AI]]
