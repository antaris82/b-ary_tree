# F0-A1: Addendum (December 2026)

`F0_ADDENDUM_2026-12.tex` / `.pdf` supplement the manuscript *Reconstructing Arithmetic from Finite Words: A Formal Study of Methods and Limits* (15 October 2026). The [manuscript](../README.md), its frozen Lean 4.28.0 source and its evidence are unchanged. Cite the manuscript as **F0** and this addendum as **F0-A1**. References in F0-A1 of the form “F0, Section n” refer to the manuscript. The numbering of both is stable; the theorems of F0-A1 carry LaTeX labels `A1:*`.

The addendum records two things:

1. The declaration correspondence with the continued Lean 4.35.0 source tree. All 463 declarations cited by the manuscript are present there with textually identical elaborated types and identical kernel axioms.
2. Later kernel-checked results that refine F0, Sections 5.3, 15, 17.3 and 17.4. These include the contrast for two-point sets between the existence of a least upper bound (equivalent to ¬P ∨ ¬¬P) and the existence of explicit supremum data (equivalent to P ∨ ¬P).

`evidence/` contains the comparison of the 463 declarations (`F0_DECLARATION_CORRESPONDENCE.tsv`), the file comparison (`F0_SOURCE_FILES.tsv`: 66 of 72 Lean files byte-identical) and the raw `#print axioms` output (`AXIOM_PROBE_F0_463.log`, `AXIOM_PROBE_LATER_RESULTS.log`). The probes ran with Lean 4.35.0 on continued-tree revision `9a30ee4`, whose Lean sources are unchanged in the later revision `fcfa0ab`.

The continued source tree is not yet public, so the later results cannot yet be rebuilt externally. Its public release will be referenced in the addendum.
