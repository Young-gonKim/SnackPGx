# update_history

One file per update, named `YYYY-MM-DD_short-topic.md`.

An entry is written when something changes that a later reader could not reconstruct from
the code and the commit log alone: a reference-database refresh, an algorithm change that
moves results, or a decision that closed an open question. Each entry states what changed,
what it was measured against, and what was deliberately *not* changed.

## Entries

- `2026-11-26_engine-port-and-cyp2d6-tie-finding.md` — engine port from `SnackPGx_AnchoredReport`
  (CYP2D6 reference base from hg38, tie flag, wildcard match counts, per-gene variant
  diagnostics), and the finding that the three published `*2/*4` samples are tied-concordant
  rather than discordant. `gene_tables/` not refreshed. Addendum 2026-11-30: the CCLM
  Supplementary and manuscript re-scored under that tie rule (SnackPGx overall 94.5% -> 95.4%
  WGS, 96.8% -> 97.8% panel), the CYP4F2 `*2` phasing ambiguity identified, and the A3
  reference-row suppression re-measured on this cohort and kept (16 published genotypes would
  be lost to recover 1). Addendum 2 2026-11-30: superseded by the first-candidate scoring policy
  (tied candidates ordered by ClinPGx diplotype frequency, concordance scored on the first one for
  all three tools); 12-gene concordance 97.9% WGS / 99.4% panel, all-gene WGS 92.8%.
  Addendum 3 2026-12-01: first-candidate withdrawn. Re-extracted raw ALDY/PharmCAT output shows
  ALDY does report ties (24 cells) while PharmCAT genuinely reports none, so the adopted rule
  credits any tied candidate and is applied symmetrically from each tool's own output. Also fixes
  the truncated PharmCAT DPYD column (33 cells) and the two `Unknown/Unknown` cells that made the
  supplementary disagree with the manuscript denominators. SnackPGx 12-gene 98.4% WGS /
  99.4% panel, highest of the three tools in both datasets. Addendum 4 2026-12-01: the `P`
  code retired (a tie containing the right answer is now `C`, so 14 `P` cells become `D`); no
  accuracy figure changes. Engine committed as `f3cf1cb` on `paper1/engine-port-and-tie-scoring`,
  not pushed; the 57 POI-rewritten workbooks excluded after verifying they are cell-identical.

## Status

This project is the manuscript 1 codebase and is **held unchanged while that manuscript is
under review**. That hold was lifted for the CCLM resubmission on 2026-11-26 for source
changes only; `gene_tables/` remains at the 2026-06-03 snapshot the manuscript describes.

Work done in the meantime happens in the sibling project `SnackPGx_AnchoredReport`
(manuscripts 2 and 3). Where a change there applies here too, it is kept as a patch under
that project's `patches/` directory so the two do not drift apart silently. As of
2026-11-06 one such patch is outstanding:

- `0001-cyp2d6-reference-base-from-hg38.patch` — recovers the CYP2D6 reference base at the
  two allele-definition columns where ClinPGx puts an IUPAC ambiguity code in the
  reference-allele row (`g.42128813G>A = R`, `g.42129130C>G = S`). Verified to apply
  cleanly to this copy. Rationale and measurements:
  `SnackPGx_AnchoredReport/update_history/2026-11-06_gene-tables-and-scoring-task-A.md`.
