<p align="center">
  <img src="images/hero.png" width="100%" alt="Illustration of a walking sequence from primates through early hominids, Neanderthal and Homo sapiens to a modern human and an artificial human, beneath a glowing DNA helix and brain">
</p>

# Artificial Human

**Genuine Need as a Precondition for Independent Artificial Agency**

*Hamed Rezaei*

📄 [Read the paper (PDF)](Artificial_Human.pdf) · DOI: [10.5281/zenodo.24898449](https://doi.org/10.5281/zenodo.24898449)

---

## Overview

Present AI systems pursue objectives that someone else assigned to them. Take the assignment away, and nothing inside the system asks it to keep going. This paper turns that intuition into a thesis about **independent artificial agency**:

> A system with substantial processing capacity can be an independent agent, and not merely a computing system, only if its processing is coupled to **genuine need**.

The paper calls such a system an **artificial human**: an artificial system with processing capacity at least comparable to a human's (with no upper bound), coupled to genuine need. By "independent agent" it means a system with goals and stakes of its own, not merely one with general capability.

The paper is **integrative**. It combines a model of consciousness as the product of processing and need, a two-loop architecture, and simulation experiments with an *artificial* need, and it states what they jointly imply. Its originality lies in the concept of the artificial human, together with an integration and a set of conditions for it, not in a new model or new data.

---

## The three claims

| | Claim |
|---|---|
| **C1 — Need alongside processing** | Genuine need must be present alongside processing for a system to be an independent agent. Processing without genuine need yields a computing system, not an independent person. |
| **C2 — Two loops, no access, no bypass** | The architecture must be two-loop. The processing loop cannot access, suppress, or bypass the need loop, or absorb the need into its own objective. If the need is neutralized anyway (so that `b = 0`), the system's will to continue goes out with it once any learned residue has faded. |
| **C3 — Genuineness is the condition; its nature is open** | What is claimed is that the need be *real, not a label*. The paper does not claim what genuine need is or what it is derived from. |

---

## The argument in brief

**Genuine need.** A variable that a program calls "hunger", "pain" or "reward" is a label. If the system reads it as an input, can weigh it against other terms, and can disregard it without cost, it is not a need in the paper's sense. A genuine need is a constraint whose force does not depend on the system representing, valuing, or modeling it.

**The model.** The paper takes two ingredients from earlier work: the product form `c = p · b` (consciousness as the product of processing capacity `p` and need `b`, with processing degrading once need exceeds a homeostatic threshold `b0`), and the two-loop architecture (a goal-directed loop plus a non-optimized need-response, combined by an urgency gate that depends on `b` alone). Three requirements follow:

| Requirement | Statement |
|---|---|
| **R1 — Coupling** | Processing and genuine need are properties of the same system, and need acts on processing. |
| **R2 — Inaccessibility** | The processing loop has no pathway to suppress, bypass, route around, or absorb the need loop. Influence is one-directional: `b` conscripts `p`; `p` does not act on `b`. |
| **R3 — Extinction** | If `b` is neutralized so that `b = 0`, the system's will to continue switches off with it. Preliminary sketch: the endogenous drive `D = D(b_t, h_t)` depends only on current need and the history of earlier need-episodes, and fades to zero without new ones. |

**Why genuine need cannot be circumvented.** The point is not that need is hard to remove, but that removal is self-defeating. In a thought experiment, a person whose needs have all been removed would behave like a computer: strike them and no reaction follows. Neutralizing a genuine need does not free the agent; it eliminates what made events matter to the agent in the first place. Bypassing a genuine need yields a computing system, not a freer agent.

**Why present systems do not qualify.** Nothing in current transformer-based architectures corresponds to a genuine need: context-window pressure, compute budgets and token limits are quantities the system reads from its input or configuration, so they are represented and tradeable. By C1, such systems are computing systems. The paper also takes up the opposing view that present language models may have morally relevant states, and states the narrower question it asks: *what in the system plays the part of need?*

**Instrumental self-preservation is a different thing.** Continuation that serves an assigned objective is worth exactly as much as the objective makes it worth, and disappears when the objective is redefined. R3 rules it out as a source of the drive `D`.

---

## What the paper does *not* claim

- It does not say what genuine need is, or how to build it.
- It does not claim that genuine need would make a system **benevolent**, and it does not address **safety**.
- It does not settle whether such a system would have experience (the zombie problem is as open here as before).
- It does not claim that an artificial, represented need of the kind studied in AIWAN could never be genuine. It regards that as very unlikely but does not rule it out.

Two further positions are held as **beliefs, not claims**, and are not argued for: that need interacting with processing would open an environment in which awareness can develop, and that human curiosity makes the eventual building of such systems likely, so that their interests need not coincide with ours.

One **assumption** is stated explicitly: that genuine need is derived from biological life. The claims C1–C3 are stated in terms of genuineness and not origin, so they would survive if this assumption turned out to be false.

---

## Empirical status

**No experiment is reported for the central claim.** A real test needs two things that do not yet exist: an answer to what genuine need is, and a way to bind an algorithm to it so that the bond cannot be separated. Any experiment before that would test a stand-in.

The paper does summarize earlier simulations with an *artificial* need. They are presented as **illustrations of why the architectural requirements matter, not as support for the claims**; no new data are added.

| Setting | Result | Reading |
|---|---|---|
| Fixed capacity (AIWAN §5.1) | Dual-loop crash rate 0.6–2.7% vs. 100% for the single-loop baseline | Bounded architectural effect |
| Learned gate (AIWAN §5.2–5.3) | Gap fell from 0.088 to 0.0002 in one setting; no erosion in two replications | Erosion where the gate is optimized against the task objective |
| Tampering (AIWAN §4) | DQN: D = +0.49 (single-loop) / +0.47 (dual-loop) vs. placebo, p < 0.0001, rising with training budget. PPO: supported for the single-loop agent, not for the dual-loop agent | Protection is lost when the agent can act on the channel; the budget claim holds per algorithm and architecture |
| Tampering ablation (DQN, dual-loop) | Crash in 0.911 of episodes with the bypass vs. 0.382 with the gate in place | About nine tenths of the extra crash rate follows the bypass itself; scoped to one architecture and one algorithm |
| Resource competition (companion simulation) | Single-loop learner took 72% of a scarce stock and blocked 92% of rival access attempts (20% when abundant); the dual-loop learner's blocking did not change with scarcity, and it crashed in every scarce-condition episode | Instrumental: blocking tracks what pays; the dual-loop null reflects failure to survive, not restraint |

**Two lessons drawn:** the protection an artificial need offers depends on how its channel is built (how its policy is optimized against the task objective, and whether the agent can act on it), and a channel can be defeated in two ways: by absorbing it into the objective (fold-back) or by disabling it (tampering). These correspond to the two prohibitions of R2. They *motivate* R2 and R3 and do not test them, because the need in AIWAN is artificial by construction.

**Limits.** Small simulated environments; specific algorithms (tabular Q-learning, DQN, PPO), one per setting except the tampering test; no tissue is simulated, and a crash ends an episode instead of damaging anything; several effects did not replicate across settings; in the resource-competition simulation the rivals were scripted and non-adaptive.

---

## Relation to prior work

| Work | How this paper differs |
|---|---|
| **Damasio and colleagues** (homeostatic machines; artificially vulnerable agents) | (1) Benevolence: the paper sees no logical reason that a system with genuine need of its own would share the world's goods with us, so benevolence does not follow from acquiring need alone (a claim about non-entailment, not a behavioral prediction). (2) Processing: these proposals add need to a machine whose processing is taken as given; here processing is a *joint necessary condition* (`c = p·b`). |
| **AIWBN** | Agrees with it and uses its formula unchanged. AIWBN committed to a need grounded in living tissue and examined behavior, safety, and ethics; this paper makes a more restricted commitment, targeting genuine need as such, and addresses a different question: what an independent artificial agent requires. |
| **AIWAN** | Its artificial need is a real object of study and a legitimate test of the two-loop architecture, but not a *genuine* need, since a hardcoded reflex satisfies AIWBN's invariance criterion by construction. Whatever its algorithm, such a system is regarded here as a philosophical zombie (a view, not a result). |
| **Homeostatic, enactive and predictive accounts** | **Solms & Friston:** ground consciousness in affect generated by homeostatic regulation, largely in the upper brainstem, which sits in tension with C1 (little cortical processing is needed); this paper's claim is narrower and treats processing as a joint necessary condition.<br>**Enactive tradition** (Jonas, Thompson; Froese & Ziemke; Boden): close to the condition of genuineness (C3) and the life-derivation assumption, but specifies neither a two-loop architecture nor requirements like R2–R3.<br>**Seth:** shares the doubt that computation alone suffices, but this paper leaves the origin of need open and holds consciousness as an assumption, not a claim.<br>**Active inference and homeostatic RL:** the regulated variable enters a single objective or generative model, where it can be traded against other terms, which is the arrangement R2 excludes. |

---

## Open questions

- What is genuine need, and does it derive from life, from other domains, or from something functional?
- How can an algorithm be bound to a genuine need so that the bond cannot be separated?
- R3 needs a testable form: what observation would show that a candidate system's drive is a function of `b` and its history alone? Resistance cannot be the criterion; the test has to trace its source. AIWBN's invariance criterion is a starting point.
- How should `p` be measured in artificial systems, and how should the AIWAN experiments be revisited under any candidate genuine need?
- **A proposed indirect human study** of the assumption that need–processing coupling builds inner experience: people with intact processing but substantially and lastingly reduced needs (for example, athymhormia) should show a small, graded decline in indirect markers of inner experience relative to matched controls. The paper describes this design as weak by construction, and a null result would weaken the model only modestly.

---

## Companion works

This paper builds on four earlier works by the same author:

| Work | Role | Link |
|---|---|---|
| **Consciousness at the Intersection** — a model of consciousness as the product of processing and biological need | Source of the product form `c = p·b` | [10.5281/zenodo.21544439](https://doi.org/10.5281/zenodo.21544439) |
| **AIWBN** — Artificial Intelligence with Biological Needs | Source of the two-loop architecture and the invariance criterion | [10.5281/zenodo.24878236](https://doi.org/10.5281/zenodo.24878236) |
| **AIWAN** — Artificial Intelligence With Artificial Need | Simulation experiments with an artificial need | Preprint: [10.21203/rs.3.rs-11862359/v1](https://doi.org/10.21203/rs.3.rs-11862359/v1) · Code and data: [10.5281/zenodo.21874522](https://doi.org/10.5281/zenodo.21874522) |
| **Do Learners with an Artificial Need Monopolize a Contested Resource?** — a pre-specified simulation | Resource-competition simulation | [10.5281/zenodo.24868792](https://doi.org/10.5281/zenodo.24868792) · Repository: [artificial-need-monopoly](https://github.com/hamedrezaeirz/artificial-need-monopoly) |

The first three are collected in [hamedrezaeirz/cpb-aiwbn](https://github.com/hamedrezaeirz/cpb-aiwbn).

```mermaid
flowchart TD
  A["Consciousness at the Intersection<br/>c = p·b"] --> E
  B["AIWBN<br/>two-loop architecture"] --> E
  C["AIWAN<br/>artificial-need simulations"] --> E
  D["Resource-competition simulation"] --> E
  E["Artificial Human<br/>genuine need as a precondition for independent agency"]
```

---

## Repository contents

```
.
├── README.md
├── Artificial_Human.pdf
└── images/
    └── hero.png
```

---

## Citation

```bibtex
@misc{rezaei2026artificialhuman,
  author = {Rezaei, Hamed},
  title  = {Artificial Human: Genuine Need as a Precondition for Independent Artificial Agency},
  year   = {2026},
  doi    = {10.5281/zenodo.24898449}
}
```

---

## AI disclosure

As stated in the paper: the author used Claude (Anthropic) for translation assistance, language editing, drafting assistance working from the author's own detailed notes, help summarizing the author's earlier papers, and identifying and verifying relevant references against their primary sources. The core ideas, the theoretical framework, the three claims, and the scientific arguments are the author's original work.

The header illustration is AI-generated.

---

## Author

**Hamed Rezaei**

## License

This paper is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) (CC BY 4.0). © 2026 Hamed Rezaei.
