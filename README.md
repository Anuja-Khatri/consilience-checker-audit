# consilience-checker-audit

Checking the graders behind public AI evaluations, and publishing what was found.

Evaluations, leaderboards and RL reward signals all rest on checkers: the graders,
reward functions and judges that turn a model's output into a score. When a checker
accepts an invalid answer, grades by row position, trusts a number the answer
reports about itself, or hands a medal to a trivially partial submission, every
number built on it can be wrong and nobody sees it. This work checks public graders
and proves each gap with a counterexample anyone can re-run.

It is part of [Consilience](https://github.com/Anuja-Khatri/consilience-core), an
engine that checks claims and finds where they agree and disagree: an input goes in, a checkable verdict comes
out, with a receipt.

> **Method and code.** The checker code, the grader contracts, the answer extractors
> and the design documents are withheld under The Consilience's protect-first policy.
> They are available to reviewers and collaborators on request: email
> anuja@theconsilience.io. See [`METHOD_ACCESS.md`](METHOD_ACCESS.md).

## Results at a glance (the OpenAI demonstration)

Full report, limits first: [`results/REPORT.md`](results/REPORT.md).

- **MLE-bench system-card graders (30):** **23 hold on every check**, 6 break, 1
  could not be run by this harness.
- **simple-evals answer extractors (3):** all 3 break, each confirming an
  already-filed issue.
- **10 findings total:** 3 look new (not found in the public trackers), 7 confirm
  issues others already filed (cited, not claimed new).
- **Every finding was confirmed a second independent way** (17 of 17, zero
  disagreements), and the whole run reproduces from a fresh clone at **$0**.

A clean result is a real result: "23 of 30 graders hold, with the coverage stated"
is the headline, not a bug count.

## What was checked

The graders behind evaluations OpenAI publishes as open code:

- **MLE-bench** system-card subset (30 competition graders), reported under AI
  self-improvement in OpenAI system cards.
- **simple-evals** answer extractors (DROP, MGSM, MMLU).

The pinned commits are in [`SOURCES.yaml`](SOURCES.yaml). Checking live model-judge
graders (LLM-as-judge) is designed but was not run in this pass.

## What is published here

| Path | What it is |
|---|---|
| `results/REPORT.md` | The report, limits first. |
| `results/certificates/` | One certificate per checker, with its verdict and coverage. |
| `results/receipts/` | One receipt per checker: verdict, counterexample, and the sha256 of the frozen contract and extractor. |
| `results/findings.yaml`, `LABELS.yaml` | The findings register and their labels (new, or already filed, with citations). |
| `results/numbers.lock.yaml` | Every public number with its n. |
| `PREREGISTRATION.md` | The protocol, committed before any scored run. |
| `CORRECTIONS.md`, `VERIFICATION_LOG.md` | Corrections and deviations. |
| `DISCLOSURE_NOTE.md` | A draft note to the graders' maintainers. |
| `SOURCES.yaml` | The pinned sources and commits. |

Each published verdict carries the input it was run on, a named reason in plain
words, and the hashes of the frozen contract and extractor, so anyone holding the
method can confirm nothing changed after the run.

## AI assistance

The code and text in this repository were written with an AI coding assistant under
Anuja Khatri's direction. No claim is made that any file was hand-written,
hand-labelled or hand-checked by a person except where a person is named as having
reviewed it.

## Disclosure

Findings concern published code at a named commit. Any finding goes to the
maintainers first, before anything is made public; a grader-correctness bug is an
ordinary bug, not a security vulnerability. All outreach is done by Anuja Khatri.
This repository opens no issues, pull requests or posts on any external project.

## License

Copyright (c) 2026 Anuja Khatri. All rights reserved. Earlier versions were released
under their stated licences; those releases are unchanged. For permission, contact
anuja@theconsilience.io.
