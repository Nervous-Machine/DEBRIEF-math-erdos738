# DEBRIEF-math-erdos738

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #738 (triangle-free graphs of infinite chromatic number and induced trees), resting on a claimed proof of the Gyárfás–Sumner conjecture**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

If a graph has infinite chromatic number and contains no triangle, must it contain every finite tree as an induced subgraph? The Gyárfás–Sumner conjecture is the finite statement behind it: for every tree T and every k, graphs with no induced copy of T and no complete subgraph on k vertices have bounded chromatic number.

Source: https://www.erdosproblems.com/738 (posed: Gyárfás; listed by Erdős (1981)).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/738.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `533232be714c194795178501e8cfbb66ef623c32`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**Jędrzej Hodor, Freddie Illingworth, Piotr Micek and Raphael Steiner**, using large language models, not named in the repository's front page; the authors say all new ideas in the argument are due to the models, submitted 2026-12-16 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-16-000053.

The authors say they have worked on the Gyárfás–Sumner conjecture since October 2026 with language models under their high-level guidance. What they have released is a Lean certificate that a formal deduction exists. They commit to digesting it, writing their own account and giving talks. The source manuscript is listed as private.

Artifacts, pinned:

- a public repository: github.com/RaphaelSteiner21/gyarfas-sumner at commit a6ddb25a09861a21d057407c49386b3de282a165 (2026-12-13); licence present; terms not read; 68 Lean files; has a lakefile

**Hong Haomiao**, using AI agents, not named in the part of the repository this register read; the maintainer directed the work, submitted 2026-12-19 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000233.

A short Lean development that passes from the finite Gyárfás–Sumner statement to this problem by the de Bruijn– Erdős compactness argument: a graph of infinite chromatic number has finite induced subgraphs needing arbitrarily many colours, these are triangle-free, and so one of them contains the tree. The maintainer writes that he relies on the reported mechanical checks, has not independently reviewed the mathematical argument, and does not claim to understand the full argument.

Artifacts, pinned:

- a public repository: github.com/dumbjack/erdos-738-lean at commit a986378924708f597fe8cacf87d49b0623c2efa6 (2026-12-21); licence present; terms not read; 4 Lean files; has a lakefile

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; no proof claim counted.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **There is no written proof of the Gyárfás–Sumner conjecture to read** (EG4): the authors' written exposition, recorded by date when it is made public

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos738.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
