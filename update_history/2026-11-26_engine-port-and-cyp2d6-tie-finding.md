# 2026-11-26 — Engine port from AnchoredReport, and the CYP2D6 `*2/*4` tie finding

Scope: `SnackPGx` (manuscript 1, resubmission to CCLM). Source changes only — `gene_tables/`
was deliberately **not** touched; see [What was left alone](#what-was-left-alone).

Ported from `SnackPGx_AnchoredReport`, where these changes were made and measured on
2026-11-06 .. 2026-11-10. Reference: `SnackPGx_AnchoredReport/docs/diplotype-scoring-notes.md`
and `SnackPGx_AnchoredReport/update_history/2026-11-06_gene-tables-and-scoring-task-A.md`.

---

## 1. The finding that prompted this: RM013 / ERR1955332 / ERR1955347 are not discordant

Reported as the main sequence-level discrepancy in the CCLM manuscript: three samples with a
published GeT-RM genotype of `*2/*4` appear in Supplementary S1/S2 as a SnackPGx call of
`*4/*10`.

The engine does not make that call. For all three samples it returns **five candidates tied
at score 1.00, `*2/*4` among them**:

```
*4/*10; *4/*160; *2/*4; *4/*39; *4/*65
```

Measured on the unmodified manuscript-1 code and tables, by running the engine headlessly
over `input files/RM/` and `input files/DRY WGS/`.

The manuscript's own concordance rule covers this case (Methods, *Comparison with GeT-RM
consensus genotype*):

> when SnackPGx reports multiple diplotype candidates that share the highest Jaccard score
> and the reference genotype is exactly one of those tied candidates, the SnackPGx call is
> considered consistent with the reference genotype under updated-definition concordance

So the three are **concordant** under the stated rule, and the Supplementary cells record a
single candidate where the engine produced a five-way tie.

### Why `*4/*10` is the one that got written down

`Diplotype.compareTo()` compares score only and returns 0 for a tie, so tied candidates keep
the enumeration order of `alleleToVariantMap`, which is a `TreeMap` keyed by allele name as a
string: `*10` < `*160` < `*2` < `*39` < `*4`. `Sample.getBatchReport()` applies no ordering of
its own. First position is therefore an artefact of string ordering, **not a call**.

Deterministic tie ordering was written and measured in the sibling project and deliberately
held — see `SnackPGx_AnchoredReport/patches/0002-deterministic-tie-ordering-SUSPENDED.patch`.
It is **not** ported here either. The consequence to carry into the manuscript instead: the
order of tied candidates is not reproducible, so every tied candidate must be reported, and
none of them may be read as "the" call.

### This was not caused or fixed by any update

Four configurations were run over the three samples (A3 reference-base recovery on/off ×
permissive-IUPAC pruning on/off):

| configuration | RM013 |
|---|---|
| manuscript 1 as-is | 5 tied at 1.00, `*2/*4` included |
| + A3 reference-base recovery | 5 tied at 1.00, `*2/*4` included (only the wildcard counts change, 4/7 → 5/9) |
| permissive-IUPAC pruning disabled | `*4/*39` alone at 1.00 — **`*2/*4` disappears** |

The candidate set is unchanged by the fix ported below, and disabling the existing pruning
block makes it worse. There is no code change to make here; the correction belongs in the
manuscript.

## 2. Ported: CYP2D6 reference base recovered from hg38 (notes §3, option A-3)

`GeneMetaData.java`. ClinPGx's CYP2D6 allele definition table carries an IUPAC ambiguity code
in the **reference-allele** row at two columns, `g.42128813G>A` = `R` and `g.42129130C>G` = `S`.
Variant keys were built as `chr22-42129130-S-G` while a detected variant's `indexID` is
`chr22-42129130-C-G`, so the column was lost in both directions: unmatched on the patient side,
and stripped as "no variant" by `AUPAC_compare("S","G")` on the candidate side. c.408G>C — the
marker separating `*10` from `*41`, with 95 alleles defined at that column — never reached
scoring.

The values are upstream data, confirmed against a table downloaded fresh on 2026-11-06, so the
table is not edited. The reference base is recovered instead from two sources that must agree:
the bundled hg38 slice (`gbase`) and the column header, which `P_SNV` has already guaranteed to
be `g.<pos><REF>><ALT>`. Both agree for both columns (`R → G`, `S → C`). Disagreement, or a
position outside the slice, skips the column with a warning rather than scoring on a guess.

Confirmed on load:

```
[CYP2D6] reference cell at g.42128813G>A is the ambiguity code 'R'; using reference base 'G' (hg38 and column header agree).
[CYP2D6] reference cell at g.42129130C>G is the ambiguity code 'S'; using reference base 'C' (hg38 and column header agree).
```

RM013 diagnostics, CYP2D6: detected 49, mapped **6 → 7**, unmapped **37 → 36**;
`chr22-42129130-C-G` moved from unmapped to mapped.

## 3. Ported: output changes (notes §4 and §3.6)

None of these move a score.

- `Diplotype.java` — `totalMatches` / `ambiguityMatches` and `display()`. A score of 1.00 says
  the candidate can explain every detected variant without contradiction; it does not say how
  firmly. Where the explanation leans on IUPAC ambiguity positions the same 1.00 rests on much
  less, and these two numbers make that visible (`*2/*4 (1.00, wildcard 6/9)`).
- `Sample.java` — `countIntersection()` becomes `countMatches()` returning
  `{total, viaAmbiguity}`. The algorithm, the order of mutations and the recursion are
  unchanged, so totals are identical. The dead `candidateCount` / `tops` / `scores` locals in
  `diplotyping()` are removed.
- `GeneContent.java` — `reviewRequired`, set when two or more candidates share the top score.
  It exists so the choice is handed to the reader; it must not be used to pick one.
- `Variant.java` — `exclusionReason`, and `RootController.java` shows it as a new **Reason**
  column in the variant table. A quality failure and an unmapped key previously looked
  identical (`Included = X` with no reason), which is how the defect in §2 stayed invisible.
- `Sample.java` — `Sample.Diagnostic` per gene: detected / mapped / unmapped / filtered with
  the keys, so a variant that never reaches scoring says so instead of simply not being there.
- `GeneMetaData.java` — `uncallableAlleles`: alleles the definition table names but cannot call
  from a variant list. For CYP2D6 that is 12, including `*5`, `*68` and the seven tandem rows
  that carry a name and no definition (`*36+*10` among them).

### Not ported from the sibling project

- `byFrequency()` in `printResult()`. In the sibling project the console orders tied candidates
  by frequency while `getBatchReport()` leaves them in enumeration order, so the same data
  exists in two different orders. Here both paths keep enumeration order, consistently.
- `MainStage.java` window title, and everything under `snackpgx.llm` — those belong to
  manuscripts 2 and 3.

## 4. Measured effect on the manuscript 1 cohort

Both datasets in full: `input files/RM/` (20 in-house GeT-RM panel) and `input files/DRY WGS/`
(70 in-silico WGS). The clinical cohort is not part of manuscript 1 and is not involved.
Comparison is notation- and order-insensitive on the candidate set and ignores Jaccard scores.

| gene | changed calls |
|---|---|
| CYP2D6 | **13** (1 RM + 12 WGS) |
| the other 14 | **0** |

Eleven of the thirteen narrow a tie while keeping the published genotype among the candidates,
so concordance is unchanged and precision improves:

| sample | before | after | published |
|---|---|---|---|
| RM020, ERR1955325, ERR1955368 | `*1/*21; *2/*21; *21/*34; *21/*39` | `*1/*21; *21/*34` | `*1/*21` |
| ERR1955327, ERR1955339 | `*1/*4; *4/*10; *4/*139; *4/*185; *4/*39; *4/*74` | same minus `*4/*39` | `*1/*4` / `*1/(*68)+*4` |
| ERR1955329, ERR1955337, ERR1955338, ERR1955344, ERR1955345 | `*1/*4; *4/*10; *4/*185; *4/*39; *4/*74` | same minus `*4/*39` | `*1/*4` |
| ERR1955389 | `*1/*4; *4/*10; *4/*39` | `*1/*4; *4/*10` | `*1/*4x2` |
| ERR1955354 | `*10/*10; *4/*10` (0.75) | `*4/*10` (0.80) | `*1/*36x2+*10` |

The remaining one needs a decision:

| sample | before | after | published |
|---|---|---|---|
| **ERR1955353** | `*1/*10` (1.00) | `*10/*19; *10/*21; *10/*39; *4/*10; *4/*39` (all 0.80) | `*1/*36x2+*10` |

`*1/*10` is no longer among the candidates. It carries c.408G>C heterozygously, and `*1/*10`
requires that variant on exactly one haplotype together with the rest of `*10` — the 1.00 was
produced by the variant being invisible to scoring, not by the candidate fitting. The published
genotype is structural (`*36x2+*10`) and CYP2D6 agreement for this sample is recorded as the
structural category `FL_2/D36_2`, so sequence-level concordance is not what it turns on. The
Supplementary cell nevertheless changes and the reported score drops below 1.00.

No published genotype that was among the candidates before is lost after, in either dataset.

## 5. Manuscript edits this implies

- Supplementary S1/S2, CYP2D6 *SnackPGx Genotype*: the three `*2/*4` samples must list the full
  tied set, not its first element; and the 13 samples in §4 must be updated.
- Results: the sentences attributing a discordance to "a `*4/*10` call instead of the published
  `*2/*4`" (one in the in-house GeT-RM paragraph for RM013, one in the in-silico WGS paragraph
  for two samples) are inconsistent with the Methods tie rule. CYP2D6 concordance recomputes
  upward in both datasets.
- Methods: one sentence that the reference base is recovered from hg38 at the two CYP2D6
  columns where ClinPGx puts an ambiguity code in the reference-allele row, and that the tables
  themselves are used unmodified.
- Methods: one sentence that the order of tied candidates is not meaningful and that all tied
  candidates are to be considered.

## What was left alone

- **`gene_tables/`** — not refreshed. The sibling project's 2026-11-06 refresh to the
  2026-08-03 ClinPGx snapshot would change 19 CYP2C19 calls in this cohort (5 RM + 14 WGS), all
  of them `*1/*2` → `*1/*2; *2/*35`, which is an IM/PM ambiguity. The published `*1/*2` stays
  among the tied candidates so concordance would hold, but the Methods snapshot date would have
  to change and 19 CYP2C19 cells would become ties. Held by decision for this resubmission.
- **Deterministic tie ordering** — held in both projects (§1).
- **CNV / copy number**, **suballele-level definitions**, **frequency-based tie-breaking** — out
  of scope; see notes §6.
- **`resources/*.xlsx` and `gene_tables/*.xlsx` showing as modified in git** — pre-existing. POI
  rewrites a workbook when it is opened from a `File` and closed, so the bytes change on every
  run while the cell values do not. Not caused by this port; no source file depends on it.

## How this was verified

The engine was built and run headlessly over both datasets before and after the port. The
runner (`BatchGenotyper` from the sibling project) was **not** added to this repository; it was
compiled against a scratch copy of this source tree so the released code stays exactly the
validated engine. If the regression needs to be re-runnable by a reviewer, that tool and
`ScoringRegression` would have to be added deliberately.

---

## Addendum, 2026-11-30 — tie-rule re-scoring of the CCLM tables, and the ERR1955353 decision

### ERR1955353: measured, and the A3 reference-row suppression is right

`*1/*10` is lost at ERR1955353 because the A3 block suppresses the reference row's own key
(`GeneMetaData.java`, the comment at the `refWasAmbiguous && r == refRowNo-1` guard). The cause is
now established: c.408G>C is **homozygous** in this sample (VAF 100%, depth 68), so two copies must
be explained, `*10` supplies one, and `*1` — whose cell at that column is the ambiguity code `S` —
supplies none once the row is suppressed. Alleles whose cell is `S` on a non-reference row still
supply an ambiguity key, which is why `*10/*19`, `*10/*21`, `*10/*39`, `*4/*10` and `*4/*39` all
reach 0.80 while `*1/*10` drops out.

The alternative — letting the reference row emit its ambiguity key — was measured on this cohort
with a temporary `snackpgx.emitAmbiguousRefRow` toggle in a scratch copy (not added to this
repository):

| | samples whose CYP2D6 candidate set changes | effect |
|---|---|---|
| reference row suppressed (shipped) | — | `*1/*10` lost at ERR1955353 |
| reference row emitted | 17 (3 RM + 14 WGS) | **`*1` disappears from 16 of them** — `*1/*2` → `*34/*39`, `*1/*21` → `*21/*34`, `*1/*4` → `*4/*10`; `*1/*10` recovered at ERR1955353 only |

Sixteen published genotypes lost to recover one. This cohort independently confirms the sibling
project's measurement on 1,197 clinical cases (`*34/*39` taking over as the sole call in 52 of
them). **No change.** ERR1955353 is recorded as a structural discrepancy (S): its published
genotype is `*1/*36x2+*10`, and the homozygous c.408G>C that defeats sequence-level scoring is
produced by the three *10-like units of that tandem — the same cause as the S calls at RM017 and
ERR1955359.

### CYP4F2 *2 is callable — the manuscript said otherwise

`*2` = g.15897578A>C, `*3` = g.15879621C>T, `*4` = both. A sample heterozygous for both variants
is `*1/*4` in cis and `*2/*3` in trans, and a variant list cannot choose. Both tie at 1.00. In
eight WGS samples and one panel sample the published genotype is `(*2)/*3`, i.e. the trans form,
and it is among the tied candidates. The Results sentence attributing these to "a legacy CYP4F2 *2
allele not present in the current ClinPGx table" was wrong on the facts and has been corrected.
`uncallableAlleles` lists only `*16` for CYP4F2, which is the diagnostic that settles it.

### What was re-scored

The engine was not changed again. The concordance rule already stated in the CCLM Methods — a
result is concordant when the reference genotype is exactly one of the tied top-scoring candidates
— was applied to every cell, and the full tied list was written into the tables in place of its
first element. Legend code `P` ("multiple candidate diplotypes consistent with the observed
variants, none matching") was applied to the tied cells where nothing matches; those were recorded
as `D`.

173 genotype cells, 39 CYP2D6 combined-genotype cells and 20 agreement cells changed. The combined
CYP2D6 genotype was recomputed from the FL_x/D36_y rule set per tied candidate; the implementation
reproduces the authors' existing value in 78 of the 79 FL_1/FL_2 cells (the one difference is
allele order), and FL_3/FL_4 cells, where the copy-number assignment depends on VAF, were left as
published.

Agreement changes, SnackPGx only (ALDY and PharmCAT report one diplotype per sample-gene and are
not scored under this rule):

| change | gene | samples |
|---|---|---|
| D → C | CYP2D6 | RM013, ERR1955332, ERR1955347 (published `*2/*4` is one of five candidates tied at 1.00) |
| D → C | CYP4F2 | RM014, ERR1955324, ERR1955345, ERR1955350, ERR1955352, ERR1955385, ERR1955386, ERR1955387 |
| D → C | CYP2B6 | ERR1955332 (`*6/*22` tied with `*1/*36` — the same three variants in trans and in cis) |
| C → S | CYP2D6 | ERR1955353 (above) |
| D → P | NAT2 | RM010, ERR1955323, ERR1955345, ERR1955381 |
| D → P | SLCO1B1 | RM005, ERR1955347, ERR1955362 |

Resulting concordance, SnackPGx:

| | in-silico WGS | in-house panel |
|---|---|---|
| overall | 851/901 (94.5%) → **860/901 (95.4%)** | 180/186 (96.8%) → **182/186 (97.8%)** |
| 12 genes common to all three tools | 745/765 (97.4%) → **753/765 (98.4%)** | 154/156 (98.7%) → **155/156 (99.4%)** |
| CYP2D6 | 59/70 (84.3%) → **60/70 (85.7%)** | 17/20 (85.0%) → **18/20 (90.0%)** |
| CYP4F2 | 57/66 (86.4%) → **64/66 (97.0%)** | 9/10 (90.0%) → **10/10 (100.0%)** |
| CYP2B6 | 69/70 (98.6%) → **70/70 (100.0%)** | unchanged |

No remaining discrepancy in either dataset is a `*4/*10` call against a published `*2/*4`.

### Files

Written beside the originals, which are untouched, in
`C:\GoogleDrive\#Research\Pharmacogenetics\#논문\1. SnackPGx 논문\CCLM\`:

- `SnackPGx_Supplementary_Tables_1130_tie-rule.xlsx` — S1/S2 re-scored, two legend rows added
- `SnackPGx_CCLM_manuscript_1130_tie-rule.docx` — the 1125 revisions accepted, then 15 text edits
  and 20 table-cell edits applied as tracked changes under the author name "Tie-rule revision"

The tally that produced Tables 1 and 2 from the supplementary agreement columns was validated by
reproducing the pre-change tables cell for cell before any edit was applied.

---

## Addendum 2, 2026-11-30 — first-candidate scoring policy

Superseding the tie rule in the addendum above, by decision: tied candidates are **ordered by
estimated diplotype frequency** and concordance is assessed on the **first listed candidate only**,
for all three tools. Both versions of the CCLM files are kept so the policy can be reverted.

### The policy

1. Every candidate tied at the top Jaccard score is still reported.
2. Order: decreasing diplotype frequency from the ClinPGx allele frequency table for the selected
   population under HWE (2pq / p²). Candidates with equal or unavailable frequency keep the engine's
   enumeration order, so CYP3A4, NAT2 and NUDT15 — for which ClinPGx publishes no allele frequency
   table — are not reordered at all rather than reordered arbitrarily.
3. Scoring on the first listed candidate. ALDY and PharmCAT returned a single diplotype in every one
   of the 1,350 sample-gene cells of both datasets, so the rule is symmetric in statement and
   constrains only SnackPGx. No reported figure now depends on being allowed several answers.
4. `P` is kept for a tie with no matching candidate; a tie whose match is not first is `D`.

### Measured effect

26 concordant cells become discordant: CYP2D6 10, NAT2 12, CYP2B6 3, NUDT15 1. CYP4F2 is unaffected
— the published `(*2)/*3` is the *more frequent* of its two tied candidates, so frequency ordering
puts it first and the gene reaches 97.0% (WGS) and 100% (panel) on a strict single-call basis.

| SnackPGx | as submitted | all ties credited | **first candidate** | ALDY | PharmCAT |
|---|---|---|---|---|---|
| WGS overall | 851/901 (94.5%) | 860/901 (95.4%) | **836/901 (92.8%)** | 802/835 (96.0%) | 789/831 (94.9%) |
| WGS 12 shared genes | 745/765 (97.4%) | 753/765 (98.4%) | **749/765 (97.9%)** | 742/765 (97.0%) | 742/765 (97.0%) |
| panel overall | 180/186 (96.8%) | 182/186 (97.8%) | **180/186 (96.8%)** | 168/176 (95.5%) | 160/166 (96.4%) |
| panel 12 shared genes | 154/156 (98.7%) | 155/156 (99.4%) | **155/156 (99.4%)** | 153/156 (98.1%) | 151/156 (96.8%) |

The headline 12-gene claim survives in both datasets. The all-gene WGS row falls below both
comparators. **RM013, ERR1955332 and ERR1955347 return to `D`**: `*4/*10` (East Asian HWE 0.00452)
outranks the published `*2/*4` (0.00126), so the originally queried discrepancy is now reported as a
discordance with its cause stated, rather than claimed concordant.

### Why frequency is reported as an ordering and not as a resolution

Measured on the 87 concordant tied cells where the published genotype literally equals exactly one
tied candidate:

| population | rankable | picks the published genotype | picks another |
|---|---|---|---|
| East Asian (default) | 49/87 | 47 (96%) | 2 |
| European | 49/87 | 47 (96%) | 2 |
| best of all nine | 52/87 | 50 (96%) | 2 |

Accuracy is good where data exists; coverage is the limit. Of 75 distinct alleles appearing in a tied
candidate, 30 have no East Asian frequency row and 10 more are explicitly zero. The two failures
(CYP2B6 ERR1955346, ERR1955391) are not data gaps: `*5/*6` outranks the published `*1/*7` even on
complete European data (0.0538 vs 0.0243).

Of 141 tied cells resolvable to phenotypes, 64 hold candidates with **different predicted
phenotypes**; in 14 the difference is between two defined phenotypes, and **11 of those 14 cannot be
ranked by frequency at all** (NAT2, no frequency table). TPMT RM015 is `*1/*3A` Intermediate against
`*3B/*3C` **Poor Metabolizer** — a thiopurine dosing difference. The ties that matter most clinically
have the least frequency data, which is why all candidates stay in the tables.

ClinPGx's own caveats support this reading: diplotype frequencies are derived from allele frequencies
under HWE (so the diplotype sheet adds no information), `*1` is a residual category computed as
1 − Σ(others) into which untested alleles default, and the source studies "would not be considered a
random sample of the general population".

### Files

In `C:\GoogleDrive\#Research\Pharmacogenetics\#논문\1. SnackPGx 논문\CCLM\`:

- `SnackPGx_Supplementary_Tables_1130_first-candidate.xlsx`
- `SnackPGx_CCLM_manuscript_1130_first-candidate.docx` — 1125 revisions accepted, then 14 text and
  21 table edits as tracked changes under the author name "First-candidate policy revision"
- `SnackPGx_CCLM_revision_report_1130.html` — the full change report and the measurements above
- the `…_1130_tie-rule.*` pair is retained as the revert target

Word count rises from 3,416 to about 4,200, which **exceeds** CCLM's usual 4,000-word limit for
original articles. Not resolved; flagged to the authors.

---

## Addendum 3 (1 Dec 2026) — any-candidate concordance, applied symmetrically

Supersedes Addendum 2. The first-candidate-only policy is withdrawn. The adopted
rule credits a call as concordant when **any** of a tool's equally scoring candidate
diplotypes matches the published reference, applied identically to SnackPGx, ALDY and
PharmCAT, with each tool's tie list taken from its own output.

### Why the earlier objection fell away

Addendum 2 recorded that ALDY and PharmCAT had 0 multi-candidate cells in 1,350
sample-gene cells, so a symmetric rule would constrain only SnackPGx. That measurement
came from the ALDY/PharmCAT extraction available at the time, which kept only the top
solution. Re-extracted raw output (`Aldy_PharmCAT_genotypes_DRY.csv`,
`Aldy_PharmCAT_genotypes_RM.csv`, 1 Dec) shows:

| tool | tie source | tied cells (raw) | in Tables S1/S2 |
|---|---|---|---|
| SnackPGx | Jaccard-tied candidates | - | 165 |
| ALDY | `aldy_diplotype_all_tied` | 24 (14 WGS, 10 panel) | 20 |
| PharmCAT | `match.json` -> `diplotypes` | 0 | 0 |

PharmCAT's 0 was independently confirmed against the raw `match.json`: the
`diplotypes` array never held more than one entry, including in all 615 cells flagged
`phased=False`. So the asymmetry is a property of the tools, not of the scoring, and
the Methods text states it rather than hiding it.

ALDY's ties mattered: the CYP4F2 `*1/*4 | *2/*3` tie is exactly the one SnackPGx has,
and the published `(*2)/*3` is the second candidate. Crediting it moves ALDY from
86.4% to 97.0% on CYP4F2 (WGS), the same place SnackPGx moves.

### Two corrections the re-extraction exposed

**PharmCAT DPYD was truncated in the submitted supplementary.** For unphased input
with more than one DPYD variant PharmCAT assigns no diplotype from the named-allele
matcher; it lists detected haplotypes and derives the phenotype from a separately
reported diplotype. The submitted tables carried only the *first* haplotype
(`c.85T>C(*9A)` where PharmCAT had found `c.85T>C (*9A) | c.557A>G`). All 33 cells
(24 WGS, 9 panel) now carry `pharmcat_reported_diplotype_CPIC`. Two were scored D
purely from the truncation and are now C: ERR1955327 `c.1601G>A (*4)/c.2846A>T` and
RM010 `c.85T>C (*9A)/c.557A>G`, both exact matches to their published genotypes.
This is not a tie and is labelled separately in the legend.

**Supplementary and manuscript disagreed on two PharmCAT cells.** ERR1955352 CYP2B6
and RM009 CYP4F2 are `Unknown/Unknown` — PharmCAT ran and matched nothing. The
supplementary coded them `N`; the manuscript's PharmCAT denominators (831, 166)
counted them as scoreable. Recoded to `Unknown/Unknown` / `D`, which reproduces the
published denominators exactly and reserves `N` for genes a tool does not call at all.
This is what made the earlier tallies read 830/165 instead of 831/166.

### Final figures

Denominators follow the submitted convention (per-tool exclusion of uncallable genes).

| scope | tool | submitted (1125) | revised (1201) |
|---|---|---|---|
| WGS all genes | SnackPGx | 851/901 (94.5%) | **860/901 (95.4%)** |
| | ALDY | 802/835 (96.0%) | 809/835 (96.9%) |
| | PharmCAT | 789/831 (94.9%) | 790/831 (95.1%) |
| WGS 12 shared | SnackPGx | 745/765 (97.4%) | **753/765 (98.4%)** |
| | ALDY | 742/765 (97.0%) | 749/765 (97.9%) |
| | PharmCAT | 742/765 (97.0%) | 743/765 (97.1%) |
| panel all genes | SnackPGx | 180/186 (96.8%) | **182/186 (97.8%)** |
| | ALDY | 168/176 (95.5%) | 168/176 (95.5%) |
| | PharmCAT | 160/166 (96.4%) | 161/166 (97.0%) |
| panel 12 shared | SnackPGx | 154/156 (98.7%) | **155/156 (99.4%)** |
| | ALDY | 153/156 (98.1%) | 153/156 (98.1%) |
| | PharmCAT | 151/156 (96.8%) | 152/156 (97.4%) |

SnackPGx is highest on both 12-gene rows in both datasets. On the all-genes WGS row
ALDY is higher, as it already was in the submitted version (96.0% vs 94.5%); that row
compares different denominators and the footnote says so.

Per-gene changes (all others unchanged; CYP3A4, CYP3A5, TPMT, UGT1A1, VKORC1 stay 100%
for all three tools in both datasets):

| dataset | gene | tool | 1125 | 1201 |
|---|---|---|---|---|
| WGS | CYP2B6 | SnackPGx | 69/70 (98.6%) | 70/70 (100%) |
| WGS | CYP2D6 | SnackPGx | 59/70 (84.3%) | 60/70 (85.7%) |
| WGS | CYP4F2 | SnackPGx | 57/66 (86.4%) | 64/66 (97.0%) |
| WGS | CYP4F2 | ALDY | 57/66 (86.4%) | 64/66 (97.0%) |
| WGS | DPYD | PharmCAT | 67/70 (95.7%) | 68/70 (97.1%) |
| panel | CYP2D6 | SnackPGx | 17/20 (85.0%) | 18/20 (90.0%) |
| panel | CYP4F2 | SnackPGx | 9/10 (90.0%) | 10/10 (100%) |
| panel | DPYD | PharmCAT | 13/15 (86.7%) | 14/15 (93.3%) |

### Cell-level inventory

| change | tool | WGS | panel | detail |
|---|---|---|---|---|
| `D`->`C` | SnackPGx | 24 | 2 | 26 cells: CYP2D6 10, NAT2 12, CYP2B6 3, NUDT15 1 |
| `D`->`C` | ALDY | 7 | 0 | CYP4F2 only |
| `D`->`P` | ALDY | 1 | 1 | SLCO1B1 ERR1955347, RM005 |
| `D`->`C` | PharmCAT | 1 | 1 | DPYD ERR1955327, RM010 |
| `N`->`D` | PharmCAT | 1 | 1 | `Unknown/Unknown` recode |
| genotype cells | ALDY | 14 | 6 | tie lists; `*36.ALDY` -> `*36` |
| genotype cells | PharmCAT | 24 | 9 | DPYD reported diplotype |

The 26 SnackPGx cells were derived independently and cross-checked against the 1125
codes: 22 were `C` in the submitted version and had been lost to the first-candidate
rule; 4 were already `D` in 1125 and are gained because a newly listed tied candidate
matches (RM013 / ERR1955332 / ERR1955347 CYP2D6 `*2/*4`, ERR1955332 CYP2B6 `*6/*22`).
ERR1955339 CYP2D6 stays `D` — published `*1/(*68)+*4`, and the 1125 version did not
accept `*1/*4` as equivalent, so that judgement is preserved.

### Resident's two questions, settled

**Q1 — should ALDY/PharmCAT codes be edited to match SnackPGx?** No, and they were
not. Every code comes from that tool's own output under the shared rule. Where codes
still differ the outputs differ: the 7 WGS CYP4F2 samples become `C` for ALDY because
ALDY emits `*2/*3` as a tied solution, while PharmCAT stays `D` because it emits one
diplotype. RM014 CYP4F2: ALDY reports no tie, so it stays `D`. RM005 SLCO1B1 and
RM010 NAT2: SnackPGx is `P` there, never `C` — those two rows of the resident's table
were misreadings. ERR1955376 CYP2D6: ALDY was already `C` in 1125.

**Q2 — should the CYP2D6 combined genotype read `*4/*10` rather than `*2/*4`?**
Neither alone. RM013 / ERR1955332 / ERR1955347 return five candidates at the same top
Jaccard score and `*2/*4` is one of them. All five are listed, `*2/*4` is credited,
and the three samples are now `C`. `*4/*10` appears first only because of the
frequency ordering, which is what made the cell look like a single call.

### Still a limitation, stated not solved

NAT2 has no ClinPGx frequency table, so its tied candidates cannot be ranked; 8 WGS
cells and 1 panel cell end as `P`, several with different predicted acetylator
phenotypes. TPMT RM015 is the sharpest case: ALDY's two tied solutions are `*1/*3`
(IM) and `*3B/*3C` (PM), a thiopurine dosing difference no unphased variant list can
settle. Crediting a match inside such a set is defensible for benchmarking a caller
and is not a clinical call; the Discussion says so.

### Files (CCLM folder)

- `SnackPGx_Supplementary_Tables_1201_any-tie.xlsx` — new
- `SnackPGx_CCLM_manuscript_1201_any-tie.docx` — new, 53 tracked changes, author
  "Any-candidate concordance revision", applied over the accepted 1125 text;
  word count 3,416 -> 3,739 (CCLM limit 4,000)
- `SnackPGx_CCLM_revision_report_1201.html` — change report
- `Aldy_PharmCAT_genotypes_{DRY,RM}.csv` — re-extracted raw input, tie-aware
- 1125_SHY pair untouched; the 1130_first-candidate pair is superseded

Also corrected in the manuscript: the submitted claim that CYP4F2 `*2` is "not present
in the current ClinPGx table" was wrong. `*2` is present and callable; only `*16` is
uncallable for CYP4F2.

Nothing committed yet.

---

## Addendum 4 (1 Dec 2026) — `P` code retired

The `P` code was introduced to mark a tie that *contained* the correct answer but could
not be resolved. Under the any-candidate rule that case is now `C`, so `P` had no
remaining meaning. All 14 `P` cells are recoded `D`: SnackPGx NAT2 8 + SLCO1B1 2 (WGS)
and NAT2 1 + SLCO1B1 1 (panel), ALDY SLCO1B1 1 (WGS) + 1 (panel).

`P` was already counted in the denominator as non-concordant, so **no accuracy figure
changes**: SnackPGx 860/901 (95.4%) WGS and 182/186 (97.8%) panel, ALDY 809/835 (96.9%)
and 168/176 (95.5%), PharmCAT 790/831 (95.1%) and 161/166 (97.0%); 12-gene 753/765
(98.4%), 749/765 (97.9%), 743/765 (97.1%) and 155/156 (99.4%), 153/156 (98.1%),
152/156 (97.4%). Only the cause-of-discrepancy cells and the legends change.

Several cause cells return to exactly their 1125 values, because `D + P` in this
revision equals `D + P` in the submitted version for those genes (WGS SnackPGx NAT2
D=14,P=5 -> D=19, here D=11,P=8 -> D=19; WGS SLCO1B1 D=8 both ways; panel ALDY
D=3,S=5 both ways). The manuscript edit count therefore drops from 53 to 46.

`D` now reads: "no listed candidate diplotype can be reconciled with the published
reference under updated-definition concordance. This includes calls for which several
candidate diplotypes were consistent with the observed variants but none of them
matched the published reference." The `P` row is deleted from both supplementary
legends and from both table footnotes. `C` / `D` / `S` / `N` / `NA` now partition the
cells without overlap.

Word count 3,416 -> 3,741.

Files updated in place (same names): `SnackPGx_Supplementary_Tables_1201_any-tie.xlsx`,
`SnackPGx_CCLM_manuscript_1201_any-tie.docx`, `SnackPGx_CCLM_revision_report_1201.html`.
The report also drops its "Two corrections" and "Resident's two questions" sections at
the author's request.

### Engine commit

`f3cf1cb` on branch `paper1/engine-port-and-tie-scoring`: the six engine source files
plus `update_history/`. Not pushed. The 57 workbooks under `gene_tables/` and
`resources/` were excluded after verifying each is cell-for-cell identical to HEAD
(54 compared cell by cell; the three `resources/` files compared at the zip-part level,
where only `workbook.xml.rels` differs and the sheet value lists are identical).
