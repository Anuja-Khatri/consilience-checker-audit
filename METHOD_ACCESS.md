# Method access

This repository reports what was found when the graders behind public AI
evaluations were checked. Under The Consilience's protect-first policy
(3 December 2026), the method and code that produced these findings are withheld
from the public repository. They are available to reviewers and collaborators on
request.

## What is withheld

- the checker code (`src/`, `check_independent.py`, `cli.py`);
- the grader contracts, schemas and answer extractors (`contracts/`, `examples/`);
- the design, strategy and research documents (`SPEC.md`, `STRATEGY.md`,
  `PRODUCT_GUIDELINES.md`, `GRADERS.md`, `research/`, `DECISIONS.md`);
- the packaging and regression scripts that run the removed code.

## What stays public here

- the full report and its limits (`results/REPORT.md`);
- the findings register (`results/findings.yaml`) and their labels (`LABELS.yaml`);
- the per-checker certificates and receipts (`results/certificates/`,
  `results/receipts/`), each with its verdict, the public source and commit it was
  taken from, and the sha256 of the contract and extractor used;
- the numbers lock (`results/numbers.lock.yaml`), corrections (`CORRECTIONS.md`),
  verification log (`VERIFICATION_LOG.md`), the preregistration
  (`PREREGISTRATION.md`), the disclosure note (`DISCLOSURE_NOTE.md`) and the
  pinned sources (`SOURCES.yaml`).

Every published verdict still carries the input it was run on, the verdict, a
named reason in plain words, and the hashes of the frozen contract and extractor,
so anyone holding the method can confirm nothing changed after the run.

## Commitment hash

The removed bundle for this pass is committed to:

```
sha256 = 4c5222b136cc90a93a7b2f982fe86472e0db905b6a80878bcfa0efef11906f4d
```

The hash is SHA-256 over the sorted `path␠␠sha256(file)` list of the removed
files (two spaces between path and hash), the same form used across the other
Consilience repositories. The per-file list is held privately in
`consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`. Anyone holding the
originals can recompute it and confirm exactly what was withheld.

## Contact

Anuja Khatri, anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.
