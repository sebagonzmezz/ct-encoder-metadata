---
title: "mixed_v1 CT dataset report (preliminary)"
description: "A plain-language description of the unified mixed_v1 CT dataset: its three sources, what metadata each source carries, and the main statistics. Preliminary: abdomenatlas2.0 metadata is a future stage."
status: "preliminary"
---

# mixed_v1 CT dataset report — preliminary

**Status:** preliminary (version 1). This report describes the dataset, not the software
that produced it. Every number below was checked against the stored files. Some numbers
will change in a later version, when we add abdomenatlas2.0 metadata (see *What comes
next*).

**Who this report is for:** anyone who needs to understand what is in the mixed_v1
dataset. No programming background is needed. Hard words are explained in the *Glossary*
at the end, and also in plain language the first time they appear.

---

## 1. What mixed_v1 is

mixed_v1 is a **unified collection of CT scans**. It holds **32,123 cases**. A *case*
here means one complete scan of one person (one volume of images). The cases come from
**three main sources**:

| source | cases | file format | what it is |
|---|---:|---|---|
| **merlin** | 15,232 | NIfTI | one large research collection with rich patient tables |
| **ct-encoders** | 12,488 | DICOM + NIfTI | a union of 15 smaller public datasets |
| **abdomenatlas2.0** | 4,403 | (none yet) | cases are present but carry **no metadata in this version** |
| **total** | **32,123** | | |

The word **ct-encoders** can be confusing: it is not one dataset. It is a *box that
contains 15 different datasets* (rsna2023-abdominal, CT-Colonography, AMOS, and 12 more).
We treat it as one source because its files live under one folder, but inside it each of
the 15 datasets keeps its own identity. We describe each of the 15 in the appendix table.

Two file formats appear across the sources:

- **DICOM** — the standard hospital format. Images are split into many small files and
  each file carries header tags (small labelled fields such as patient age).
- **NIfTI** — a research format. Each scan is a single file (`.nii.gz`) and geometry is
  stored in a small header table instead of per-file tags.

### 1.1 The dataset at a glance

| property | merlin | ct-encoders | abdomenatlas2.0 |
|---|---:|---:|---:|
| cases | 15,232 | 12,488 | 4,403 |
| datasets inside | 1 | 15 | 1 |
| file format | NIfTI | DICOM (9,077) + NIfTI (3,411) | none in this version |
| patient age available | 15,187 | 6,925 | 0 |
| sex available | 15,187 | 7,261 | 0 |
| race available | 15,187 | 119 | 0 |
| scanner make available | 15,187 | 5,182 | 0 |
| scanner model available | 15,187 | 3,162 | 0 |
| tube voltage (KVP) available | 15,187 | 8,892 | 0 |
| tube current (mA) available | 15,187 | 4,207 | 0 |
| exposure time (ms) available | 0 | 4,131 | 0 |
| CTDIvol (mGy) available | 0 | 522 | 0 |
| scan orientation known | 15,232 | 9,069 | 0 |

Reading tip: "available" means *the value is present for that many cases*. A source with
0 simply does not carry that field at all. The four acquisition settings (KVP, tube
current, exposure time, CTDIvol) come from the scan headers; the last three can change
between slices of one scan, so a case is "available" when at least one slice carries a
usable value — see *Acquisition settings that vary across slices* in §2.9.

---

### 1.2 Source 1 — merlin

merlin is the largest single source: **15,232 cases**, all in NIfTI format. It is the
only source that carries a full patient table, so it is the most complete for
demographics:

- **Age, sex, race** are present for 15,187 cases (45 cases have no age/sex — see
  limitations).
- **Scanner make and model** are present for 15,187 cases. merlin also carries
  **tube voltage (KVP)** and **tube current** in its patient table.
- **Orientation:** every merlin case has the same **LAS** orientation (see *Orientation* below).
- merlin also carries a disease/task label column and a split column (train/test).

Because merlin is so complete, most unified statistics are strongly influenced by it.
Where a statistic is dominated by merlin we say so.

### 1.3 Source 2 — ct-encoders (a union of 15 datasets)

ct-encoders holds **12,488 cases** split across **15 datasets**. 9,077 of them are in
DICOM format and 3,411 in NIfTI format (the three NIfTI datasets are AMOS, AbdomenCT-1K
and RAOS). Because the 15 datasets are small and uneven, their metadata is uneven too:

- **Age** is present for 6,925 cases, concentrated in rsna2023-abdominal (4,660), AMOS
  (1,556), HCC-TACE-Seg (553), Spine-Mets-CT-SEG (54) and Adrenal-ACC-Ki67-Seg (102).
- **Sex** is present for 7,261 cases (rsna2023 4,660, AMOS 1,556, Mediastinal 467,
  RAOS 413, Adrenal 119, Spine 40, HCC 6).
- **Race** is present for only 119 cases (all Adrenal-ACC-Ki67-Seg). Race therefore
  exists for merlin + Adrenal only, nowhere else.
- **Scanner make / model** are present for 5,182 / 3,162 cases, mostly in the DICOM
  datasets that store DICOM header tags.
- **Tube voltage (KVP)** is present for 8,892 cases in 10 of the 12 DICOM datasets.
  Two datasets carry no KVP: CT-Lymph-Nodes (the tag is absent) and Pancreas-CT (the
  tag is blank). The NIfTI datasets (AMOS, AbdomenCT-1K, RAOS) carry no KVP.
- **Tube current, exposure time and CTDIvol** come from the same DICOM headers:
  4,207 / 4,131 / 522 cases. These settings can change between slices of one scan;
  we store five summary numbers per case instead of one value (see §2.9).
- **Orientation:** the DICOM datasets store orientation as direction cosines; we convert
  them to a label (see *Orientation*). 9,069 cases get a label; 8 do not.

The appendix table lists all 15 datasets with their case counts and which fields they
carry; the appendix *the external metadata files behind each dataset* lists the
individual files those fields come from.

### 1.4 Source 3 — abdomenatlas2.0 (metadata pending)

abdomenatlas2.0 contributes **4,403 cases** to the unified count, but in this version it
carries **no metadata at all**: no age, no sex, no geometry, no orientation. We call this
a *void*. The cases are real scans; only the descriptive fields are missing.

This is expected, not an error. Adding abdomenatlas2.0 metadata is a **future stage** of
the project. When that stage runs, the abdomenatlas2.0 column in every table in this
report will fill in, and the totals will change. Until then, read every abdomenatlas2.0
number below as *pending*. From the file side the same void is recorded in the appendix
*the external metadata files behind each dataset*: no metadata files were collected for
abdomenatlas2.0.

---

## 2. Results by attribute

The sections below describe the dataset. Each section shows pictures
(regenerable) and short plain-language captions. Unified numbers use the 15,232 merlin cases plus 12,418/12,488 ct-encoders cases, totaling 27,650 cases analyzed. The 4,403 abdomenatlas2.0 cases along with 70 ct-encoders cases (see §2.11) are excluded from the unified analysis, unless stated otherwise.

### 2.1 Coverage: patients, studies, series

A *series* is one scan; a *study* is one appointment (may hold several series); a
*patient* is one person (may hold several studies). For the 12 DICOM datasets we counted
the three levels. They match the published dataset documentation exactly. Unique patients
and studies **cannot be counted for the NIfTI datasets**: merlin, AMOS, AbdomenCT-1K and
RAOS have no patient or study level — each case is a single volume — so their patient and
study columns are empty. In the right-hand panel only the DICOM datasets appear as bars.

Both panels use the same population: all 17 datasets — abdomenatlas2.0 included (its
4,403 cases carry no ids) — but excluding the 70 inconsistent-attribute cases of §2.11.
The appendix table lists the full per-dataset case counts; the difference is exactly
those excluded cases (TCGA-KIRC 972 − 68, Adrenal 119 − 1, HCC 553 − 1).

![Coverage: cases and unique ids per dataset](../artifacts/phase3_e_fig_coverage.png)

*Caption: left = cases per dataset, excluding the 70 inconsistent-attribute cases
(§2.11); right = unique patients / studies / series over those same cases (log scale;
only the DICOM datasets have these levels). Most datasets are close to 1:1:1; rsna2023
and the multi-study sets are not.*

Across all sources only **1** patient id appears in more than one dataset (id 15040, in
Spine-Mets-CT-SEG and rsna2023). So patient-level de-duplication across datasets is
almost empty; the meaningful de-duplication is *within* a dataset (see appendix).

### 2.2 Completeness

The heatmap below shows, for each dataset, the fraction of its cases with a
**valid** value for each attribute. Dark blue = valid for almost all cases; pale = not
valid. It makes the gaps visible at a glance: race is valid for only two datasets;
KVP for eleven. "Valid" is the definition each attribute's section uses in its
valid/invalid/missing table: age parses to a number (§2.3), sex is M or F (§2.4),
race is a specific category (§2.5), thickness, spacing and slice count are present
and positive (§2.6), orientation is a specific code (§2.7). The attributes without
such a table (make, model, KVP, labels, patient id) count any present value. The
four acquisition settings that can vary between slices (§2.9) are not in these
figures.

![Metadata completeness heatmap](../artifacts/phase3_e_fig_completeness.png)

*Caption: fraction of each dataset's cases with a valid value for each attribute.
Use it to see which dataset carries which fields. abdomenatlas2.0 is not included
(its metadata is pending).*

![Attribute validity: valid vs invalid/missing](../artifacts/phase3_e_fig_validity.png)

*Caption: for each attribute, the cases with a valid value (blue) and the cases
without one — invalid or missing (orange) — over the merlin + ct-encoders cases;
each pair sums to 27,650. abdomenatlas2.0 is not included (its metadata is
pending).*

![Attribute share by dataset, column-normalised](../artifacts/phase3_e_fig_validity_share.png)

*Caption: which dataset dominates each attribute. Cell text = number of cases with a
valid value; colour: within each column the largest cell is darkest. abdomenatlas2.0
is not included.*

### 2.3 Age

Age is available for 22,111 of the 27,650 ct-encoders + merlin cases kept by the
exclusion rule (§2.11); before the rule those two sources hold 12,488 + 15,232 = 27,720
cases. abdomenatlas2.0 is **not** in this denominator: its metadata has not been
evaluated yet (see *Source 3*). The six datasets that carry age are merlin, rsna2023,
AMOS, HCC, Spine and Adrenal. Some age values are free text (for example the word
`Unknown` in rsna2023, 55 cases) and cannot become a number; they are counted as
"available" but not plotted. In the subplot titles, `n=x/m` means x = cases with a valid
age value, m = cases kept by the exclusion rule (for the unified panel, the ct-encoders +
merlin cases the exclusion rule keeps).

Of the 22,111 available ages, normalization separates the 22,056 that parse to a
number from the 55 that do not; the other 5,539 cases carry no age value at all:

| status | cases |
|---|---:|
| valid — parses to a number | 22,056 |
| invalid — present but not a number (`Unknown`) | 55 |
| missing — no age value | 5,539 |
| **total** | **27,650** |

Within the 22,056 valid ages, 115 rsna2023 cases store age as the open-ended band
`90+`. The parser reads the leading integer, so each counts as age 90 — which pins
the top bin of the histogram at 90. Treating `90+` as a true open-ended band rather
than a point value is future work.

![Age distribution: unified histogram plus one panel per dataset that carries age](../artifacts/phase3_e_fig_age.png)

*Caption: age in years. The left-top panel pools merlin + ct-encoders; the other panels
are one per dataset. merlin and rsna2023 dominate the pooled shape. Ages cluster in
middle age (40–70).*

### 2.4 Sex

Of the 27,650 cases, normalization separates the 22,392 with a valid sex (M or F) from
the 55 that are present but normalize to `unknown`; the other 5,203 cases carry no sex
value at all:

| status | cases |
|---|---:|
| valid — M or F after normalization | 22,392 |
| invalid — present but not M/F (`unknown`) | 55 |
| missing — no sex value | 5,203 |
| **total** | **27,650** |

![Sex across the unified dataset](../artifacts/phase3_e_fig_sex_unified.png)

*Caption: sex across the ct-encoders + merlin cases. Valid sex (M+F) is 22,392 of the
27,650; the `unknown` bar carries the 5,258 without a valid sex value. abdomenatlas2.0
is not in this denominator (its metadata is pending).*

![Sex by dataset, stacked](../artifacts/phase3_e_fig_sex.png)

*Caption: sex per dataset after normalisation (M/F only).*

### 2.5 Race

Race exists for only two datasets: merlin (15,187) and Adrenal-ACC-Ki67-Seg (119). It
is not a dataset-wide field. Of the 27,650 cases, 15,305 carry a race value — 15,187
merlin and 118 Adrenal (the exclusion rule of §2.11 removes one Adrenal case); of those,
10,949 name a specific category while 4,356 are recorded as `Other` or `Unknown` and
count as invalid. The remaining 12,345 cases have no race value at all:

| status | cases |
|---|---:|
| valid — a specific race category | 10,949 |
| invalid — `Other` or `Unknown` | 4,356 |
| missing — no race value | 12,345 |
| **total** | **27,650** |

![Race distribution](../artifacts/phase3_e_fig_race.png)

*Caption: valid race categories across merlin + Adrenal (the `Other`/`Unknown` group is
excluded from the figure). White is the largest group.*

### 2.6 Scanner geometry (matrix, slices, spacing, thickness)

These fields describe the shape of the scan: the image matrix (rows × columns), how
many slices each scan has, the in-plane pixel spacing, and how thick each slice is.
They are present for most cases except abdomenatlas2.0 (and a few small gaps).

The six geometry fields are related to each other; the heatmap below shows the
Spearman (rank) correlation between them across the merlin + ct-encoders cases
kept by the exclusion rule (§2.11). The colour scale is diverging: +1 (red) means
the two fields grow together, -1 (blue) means one grows while the other shrinks,
and white means no monotonic relation.

![Attribute correlations](../artifacts/phase3_e_fig_geometry_corr.png)

*Caption: Spearman (rank) correlation between rows, cols, slices, spacing_x,
spacing_y and slice thickness; merlin + ct-encoders kept by the exclusion rule,
pairwise-complete (27,650 / 27,497 cases).*

#### 2.6.1 Matrix size

All 27,650 cases carry both matrix dimensions:

| status | cases |
|---|---:|
| valid — both dimensions present and positive | 27,650 |
| invalid — present but not positive values | 0 |
| missing — no matrix value | 0 |
| **total** | **27,650** |

All datasets except RAOS and rsna2023 store only two square matrix sizes. The top
left panel pools every case that carries matrix fields: 26,691 at 512×512, 379 at
768×768, and an *other* bar for the 580 irregular cases (413 RAOS + 167 rsna2023;
log scale, so the small bars stay visible). The top right panel shows the 768×768
cases per dataset: only AMOS (377) and CPTAC-CCRCC (2) carry that size. The bottom
row is 2D histograms (x = columns, y = rows) of the irregular sets: RAOS has no
square matrix at all — 413 cases spread over 338 distinct row×column pairs — and the
rsna2023 rectangular cases form thin horizontal bands (rows fixed, columns varying).

![Matrix size](../artifacts/phase3_e_fig_matrix.png)

*Caption: top left = matrix sizes pooled (log scale; 'other' = the irregular RAOS +
rsna2023 cases); top right = 768×768 cases per dataset; bottom = 2D histograms, one
cell per (rows, columns) pair: RAOS and the rsna2023 rectangular cases.
abdomenatlas2.0 carries no matrix fields and appears in no panel.*

#### 2.6.2 Number of slices

Every case in the pool carries a slice count:

| status | cases |
|---|---:|
| valid — slice count present and positive | 27,650 |
| invalid — present but not a positive value | 0 |
| missing — no slice count | 0 |
| **total** | **27,650** |

![Number of slices (linear x)](../artifacts/phase3_e_fig_n_slices_linear.png)

*Caption: how many slices each scan contains (linear x axis). Ranges from 23 to 1,727.*

![Number of slices by dataset — boxplots](../artifacts/phase3_e_fig_n_slices_box.png)

*Caption: boxplots of the number of slices per dataset (shared x axis), for a direct
comparison of the distributions.*

#### 2.6.3 In-plane pixel spacing

The in-plane pixel spacing is stored as two values per case: spacing_x and
spacing_y. Among the merlin + ct-encoders cases kept by the exclusion rule (§2.11),
the two values are equal in 27,491 of the 27,650 that carry both; the 159 unequal
cases are all from rsna2023-abdominal. Both values are present and positive for
every case — the unequal ones are real anisotropic spacings, not errors:

| status | cases |
|---|---:|
| valid — both spacing values present and positive | 27,650 |
| invalid — present but not positive values | 0 |
| missing — no spacing value | 0 |
| **total** | **27,650** |

![spacing_x == spacing_y?](../artifacts/phase3_e_fig_pixel_spacing_xy.png)

*Caption: left = cases where spacing_x equals spacing_y (27,491) versus where it
does not (159; log scale); right = 2D histogram of the 159 unequal rsna2023 cases
(x = spacing_x, y = spacing_y).*

The equal-spacing cases are described by the histogram grid and the boxplots below.

![In-plane pixel spacing](../artifacts/phase3_e_fig_pixel_spacing.png)

*Caption: distance between pixel centres in the image plane (mm, linear x axis);
equal-spacing cases only.*

![In-plane pixel spacing by dataset — boxplots](../artifacts/phase3_e_fig_pixel_spacing_box.png)

*Caption: boxplots of the in-plane pixel spacing per dataset (shared x axis);
equal-spacing cases only.*

#### 2.6.4 Slice thickness

Slice thickness is present for 27,497 of the 27,650 cases. The 153 missing are
CT-Lymph-Nodes (151 — that dataset does not store the thickness tag at all) and two
Pancreas-CT cases:

| status | cases |
|---|---:|
| valid — thickness present and positive | 27,497 |
| invalid — present but not a positive value | 0 |
| missing — no thickness value | 153 |
| **total** | **27,650** |

![Slice thickness](../artifacts/phase3_e_fig_slice_thickness_linear.png)

*Caption: slice thickness in millimetres (linear x axis). Thinner slices give more,
finer slices.*

![Slice thickness by dataset — boxplots](../artifacts/phase3_e_fig_slice_thickness_box.png)

*Caption: boxplots of slice thickness per dataset (shared x axis), for a direct
comparison of the distributions.*

### 2.7 Orientation

Orientation tells which way the scan is stored in space. We use three-letter codes: each
letter is one body axis (L/R = left/right, A/P = front/back, S/I = head/feet). Of the
27,650 cases, 27,358 carry a specific orientation code; the other 292 have a scan
header that carries no orientation information (`unknown`) and count as invalid. No
case is missing a value: 8 cases initially looked orientation-less because their
stored values differ only by rounding noise (sixth-decimal drift, a signed zero) —
the orientations are numerically identical, so they count as valid:

| status | cases |
|---|---:|
| valid — a specific orientation code | 27,358 |
| invalid — present but no orientation info (`unknown`) | 292 |
| missing — no orientation value | 0 |
| **total** | **27,650** |

![Orientation](../artifacts/phase3_e_fig_orientation.png)

*Caption: valid orientation codes per case, both camps pooled (the `unknown` group is
excluded from the figure). Most scans store a consistent orientation (LAS 17,271 /
LPS 8,686). A small group is genuinely tilted ("oblique", 161 cases, all rsna2023) and
we keep it as its own category rather than forcing it onto an axis. The 292 `unknown`
cases have a scan header that carries no orientation information; we report them as
unknown, we do not guess.*

The appendix (§5) shows the 292 unknown cases as pictures — the middle slice of each
volume in the acquisition plane, for manual checking. It also shows the 161 oblique
cases as pictures, sorted smallest-to-largest tilt, so the tilt can be seen directly.

### 2.8 Tube voltage (KVP)

Tube voltage (KVP) is a scanner setting: the voltage across the X-ray tube, in
kilovolts (kV). It is present for merlin (from its patient table, 15,187 cases) and
for 8,892 ct-encoders cases (from the scan headers of 10 of the 12 DICOM datasets).
Two DICOM datasets carry no KVP at all — CT-Lymph-Nodes (the tag is absent) and
Pancreas-CT (the tag is blank) — and the three NIfTI datasets other than merlin carry
none either.

![KVP (merlin + DICOM)](../artifacts/phase3_e_fig_kvp.png)

*Caption: tube voltage in kilovolts — merlin + the 12 DICOM datasets, n=24,010 of the
27,650 unified cases. Most scans run at 100 or 120 kV (22,083 of 24,010); the range is
70–150 kV.*

### 2.9 Acquisition settings that vary across slices

Four scanner settings are not fixed for a whole scan: the scanner can change them
between slices — for example, it lowers the tube current where the body is thinner.
For these four attributes we therefore store **five numbers per case** — the minimum,
maximum, mean, median and standard deviation over the slices — instead of one value:

| setting | unit | cases with values | of which vary across slices |
|---|---|---:|---:|
| tube current | mA | 4,207 | 1,572 |
| exposure | mAs | 4,205 | 1,646 |
| exposure time | ms | 4,131 | 105 |
| CTDIvol (dose index) | mGy | 522 | 366 |

(Counts are over the stored, cleaned values — see the data-quality notes below;
on raw values the vary counts are 1,572 / 1,647 / 105 / 373.)

The five columns live in the case table as `winner::<attribute>_min` … `_std` and are
header-only: no external source carries them for the DICOM datasets. Their semantics:
a scan with one constant value gets that value in all five columns (std = 0); a scan
without the attribute gets five empty columns; a scan with values on only some slices
gets the statistics over the usable slices. Unlike slice thickness, pixel spacing, KVP
and spiral pitch factor (the four exclusion fields — §2.11), variation
in these four settings never excludes a case: the statistics summarise the variation
instead.

merlin is different: it carries tube current as a single value in its patient table
(15,187 cases, `winner::xraytubecurrent`) and does not carry the other three at all.
The two tube-current columns are separate on purpose — a single merlin value and the
five DICOM statistics answer different questions.

Two data-quality notes (full evidence in the findings docs):

- **Exposure** records 0 on some slices — a recording omission, not a physical zero
  (all three affected cases are genuine diagnostic scans; two all-zero cases get no
  values). A second family of 40 cases records exposure exactly 1.0, a placeholder
  that contradicts tube current × exposure time by one to two orders of magnitude;
  their exposure statistics are not quantitatively meaningful (see *Limitations*).
- **CTDIvol** carries garbage values on some slices (uninitialised-float artifacts
  like ±3.7×10¹⁹, zeros and negatives). A value counts as usable only inside
  (0, 100] mGy. All 953 junk rows sit in 8 Adrenal-ACC-Ki67-Seg cases; one case is
  junk-only and gets no CTDIvol values. Exposure time and tube current needed no
  cleaning at all (ranges 50–15,860 ms and 32–1,348 mA).

**Figure: the five per-case representative measurements, per may-vary setting**

One figure per setting, five panels: the distribution across the unified
population of the per-case minimum, maximum, median, mean and standard
deviation over slices — the five columns of the table above. Only cases
carrying the attribute are plotted (post-exclusion unified population: tube
current 4,140, exposure 4,138, exposure time 4,064, CTDIvol 522 cases);
merlin's single-value tube-current column is separate by design and is not
shown here. Constant scans contribute std = 0 — the spike at zero in the std
panels — and the right tails are the high-tube-current / long-exposure-time
scans.

![Tube current, per-case statistics](../artifacts/phase3_e_fig_mv_stats_tube_current.png)
![Exposure, per-case statistics](../artifacts/phase3_e_fig_mv_stats_exposure.png)
![Exposure time, per-case statistics](../artifacts/phase3_e_fig_mv_stats_exposure_time.png)
![CTDIvol, per-case statistics](../artifacts/phase3_e_fig_mv_stats_ctdivol.png)

*Caption: may-vary settings, per-case representative measurements across the
unified population (post-exclusion merlin + ct-encoders cases carrying the
attribute): tube current n=4,140; exposure n=4,138; exposure time n=4,064;
CTDIvol n=522. One panel per statistic (min, max, median, mean, std) over the
slices of each case; the std panels' zero spike is the constant-value scans.*

### 2.10 Labels

Many datasets carry outcome or annotation labels (for example tumour response, injury
labels, organ masks). The picture shows, per dataset, how many cases have at least one
label field.

![Label availability per dataset](../artifacts/phase3_e_fig_labels.png)

*Caption: cases with at least one label, per dataset. abdomenatlas2.0, CPTAC-CCRCC,
Pancreas-CT and Prostate carry no label fields in this version.*

### 2.11 Series with inconsistent acquisition attributes

A case is one scan: one stack of slices stored together. In most cases every slice of
the stack carries the same acquisition values. In 70 cases this is not true: the slices
mix two or three different values for one of four scanner settings — slice thickness,
in-plane pixel spacing, KVP (tube voltage), or spiral pitch factor (how far the table
travels per gantry rotation during a helical scan). We keep these 70 cases out of the
unified numbers in §2.6 and §2.8; they are counted in the per-dataset columns but not in
the unified statistics.

The four settings fail at different rates: slice thickness in 67 cases, pixel spacing in
2, KVP in 1, spiral pitch factor in 2. The 2 pixel-spacing cases are among the
thickness cases (they mix two settings at once), so the field counts sum to 72 across
70 cases. By dataset: TCGA-KIRC 68, Adrenal-ACC-Ki67-Seg 1, HCC-TACE-Seg 1. The case
list is `artifacts/phase3_e_excluded_varying_series.csv`.

The three pictures below show all 70 of these cases, one panel per case: the 67
cases with inconsistent thickness (two of which also vary in pixel spacing) plus three
cases that vary in a single other setting (one in KVP, two in spiral pitch factor). Each panel is
the case cut in the coronal plane (the plane that splits the body into front and back
halves); we show a non-acquisition plane on purpose, so one panel spans the whole stack.
Every panel is rescaled to a square canvas so the panels compare directly; that
stretches or compresses the head-to-foot axis per case (stack lengths run from 57 to
425 slices against 512 left-right pixels). A Subject ID that appears twice contributed
two inconsistent series. The pictures show anatomy, not the values; the values are in the
appendix table (§5).

![Cases with inconsistent attributes, grid 1 of 3](../artifacts/phase3_e_fig_thickness_grid1.png)
![Cases with inconsistent attributes, grid 2 of 3](../artifacts/phase3_e_fig_thickness_grid2.png)
![Cases with inconsistent attributes, grid 3 of 3](../artifacts/phase3_e_fig_thickness_grid3.png)

*Caption: the 70 cases with inconsistent acquisition attributes, three grids of 24 panels
(grid 3 has two empty slots). One panel per case: the mid-slice of the volume in the
coronal plane, fixed soft-tissue window (W:400/L:40), rescaled to a square canvas per
case; titles are Subject IDs, the two pixel-spacing cases are marked "spacing also
varies", and the three single-setting cases carry a tag naming the inconsistent
attribute (KVP or pitch).*

Appendix §5 repeats the case list as text — one row per case, with the slice count,
the number of thickness blocks, and the thickness of each block in instance-number
order (`artifacts/phase3_e_thickness_blocks.csv`) — plus the three single-setting
cases, whose rows describe their KVP or pitch blocks instead.

---

## 3. Known limitations

| limitation | what it means | changes in a future stage? |
|---|---|---|
| abdomenatlas2.0 has no metadata | 4,403 cases count toward totals but carry no fields | **yes** — metadata stage will fill them |
| 70 cases excluded from unified numbers | scans whose slices mix two thicknesses/spacing/KVP/pitch values; kept out of unified stats, listed separately (§2.11) | no (deliberate) |
| Manufacturer field carries vendor noise | `0008|0070` holds 16 values: one vendor spelled several ways (`SIEMENS`/`Siemens`, `Philips`/`Philips Medical Systems`) and non-manufacturer names (`NMS`, `Barco`, `Vital Images`, `MGH 3D RAD CAD X Lab`); one GE model (LightSpeed VCT) is tagged with a hospital-lab name on 264 files; the model field (`0008|1090`) is the reliable vendor anchor | no |
| KVP missing for some sources | CT-Lymph-Nodes (tag absent), Pancreas-CT (tag blank) and the three non-merlin NIfTI datasets carry no tube voltage | no |
| 40 cases record exposure exactly 1.0 | a placeholder that contradicts tube current × exposure time by one to two orders of magnitude; their exposure statistics are not quantitatively meaningful (kept and documented, not banned — §2.9) | no |
| CTDIvol values need a cleaning rule | only (0, 100] mGy counts as usable; all 953 junk rows (float artifacts, zeros, negatives) sit in 8 Adrenal cases; the 1 junk-only case gets no CTDIvol values | no |
| contrast use and acquisition phase not extracted | both live only in messy free text (no clean DICOM tag); a future free-text normalization task could cover both | **yes** — candidate future task |
| body-part field absent | no dataset decided a body-part field, so it is a gap | no |
| 292 orientation gaps (`000`) | scan headers with no orientation; reported, not guessed | no |
| rsna2023 `Unknown` age (55) and sex (53) | free-text values that are not numbers | no |
| one AMOS case with a duplicated metadata id (500) | the public AMOS CSV lists two patients under id 500; the extra row is an MRI record outside mixed_v1. The mixed_v1 case (the male one) counts as M | no |

## 4. What comes next

1. **abdomenatlas2.0 metadata stage** — extract and add its fields; this report's
   abdomenatlas2.0 column fills in and totals change.
2. **Contrast use and acquisition phase** — both live only in messy free text in the
   DICOM headers (no clean tag); a free-text normalization task could extract them
   for the datasets that carry them.

## 5. Glossary and appendix

**Glossary**

- **case** — one complete CT scan of one person (one volume).
- **series** — one scan; a study may contain several series.
- **study** — one appointment; may contain several series.
- **patient** — one person; may contain several studies.
- **DICOM** — hospital standard format; many small files, each with header tags.
- **NIfTI** — research format; one file per scan (`.nii.gz`).
- **KVP** — tube voltage in kilovolts, a scanner setting.
- **tube current** — the X-ray tube current in milliamperes (mA), a scanner setting.
- **exposure time** — how long the X-rays were on for one slice, in milliseconds (ms).
- **exposure (mAs)** — tube current × exposure time / 1000, in milliampere-seconds
  (mAs); the X-ray exposure of one slice.
- **CTDIvol** — a standard dose index for CT scans, in milligray (mGy).
- **orientation code** — three letters, one per body axis (L/R, A/P, S/I).
- **topogram / localizer** — a quick 2-D preview scan, not a full volume.
- **void** — a source that contributes cases but no metadata (abdomenatlas2.0 here).

**Appendix: the 15 ct-encoders datasets**

| dataset | cases | format | age | sex | race | make | model | KVP | labels |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| rsna2023-abdominal | 4,660 | DICOM | 4,660 | 4,660 | 0 | 0 | 0 | 4,660 | 4,660 |
| CT-Colonography | 1,697 | DICOM | 0 | 0 | 0 | 1,606 | 1,606 | 1,697 | 1,697 |
| AMOS | 2,252 | NIfTI | 1,556 | 1,556 | 0 | 1,556 | 1,556 | 0 | 1,556 |
| TCGA-KIRC | 972 | DICOM | 0 | 0 | 0 | 972 | 0 | 971 | 972 |
| AbdomenCT-1K | 746 | NIfTI | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| HCC-TACE-Seg | 553 | DICOM | 553 | 6 | 0 | 6 | 0 | 553 | 553 |
| Mediastinal-Lymph-Node-SEG | 467 | DICOM | 0 | 467 | 0 | 467 | 0 | 467 | 467 |
| RAOS | 413 | NIfTI | 0 | 413 | 0 | 0 | 0 | 0 | 413 |
| CPTAC-CCRCC | 278 | DICOM | 0 | 0 | 0 | 278 | 0 | 278 | 278 |
| CT-Lymph-Nodes | 151 | DICOM | 0 | 0 | 0 | 0 | 0 | 0 | 151 |
| StageII-Colorectal-CT | 121 | DICOM | 0 | 0 | 0 | 121 | 0 | 121 | 121 |
| Adrenal-ACC-Ki67-Seg | 119 | DICOM | 102 | 119 | 119 | 119 | 0 | 106 | 119 |
| Spine-Mets-CT-SEG | 54 | DICOM | 54 | 40 | 0 | 54 | 0 | 36 | 54 |
| Prostate-Anatomical-Edge-Cases | 3 | DICOM | 0 | 0 | 0 | 3 | 0 | 3 | 3 |
| Pancreas-CT | 2 | DICOM | 0 | 0 | 0 | 0 | 0 | 0 | 2 |

### Appendix: the external metadata files behind each dataset

This appendix lists the external files that may contain relevant metadata for each
dataset — not only files already consolidated into the long tables, but for example
papers (`.pdf`) or ReadMe files too — one bullet per file, with a short description.
The files currently listed are the consolidated metadata files of the collection
manifest (`data/metadata_long/_manifest.csv`, status `consolidated`) — 45 files
across 15 of the 17 mixed_v1 datasets — curated by hand. Files live under
`data/metadata/<dataset>/`. Dataset header metadata is not listed here: the
header-derived fields (scanner settings, geometry, orientation) come from the shared
header store, a separate extraction route (see the notes below). Datasets with nothing
to list say so explicitly.

#### merlin

- `metadata.csv` (CSV, 25,414 rows) — study-level table: age, sex, race, contrast
  phase, scanner manufacturer and model, tube voltage, slice thickness, tube current;
  keyed by study id.
- `five_years_disease_task.csv` (CSV, 12,416 rows) — study-level five-year disease
  outcomes (cardiovascular disease, ischemic heart disease, hypertension, diabetes,
  chronic kidney disease, osteoporosis) plus the merlin split assignment.

#### rsna2023-abdominal

- `train_2024.csv` (CSV, 3,147 rows) — one row per train patient: injury labels for
  bowel, extravasation, kidney, liver and spleen (healthy / injury grades).
- `train_demographics_2024.csv` (CSV, 3,147 rows) — age and sex per patient.
- `train_series_meta.csv` (CSV, 4,711 rows) — per-series quality metadata: aortic
  Hounsfield units and an incomplete-organ flag.
- `image_level_labels_2024.csv` (CSV, 15,632 rows) — slice-level injury annotations:
  patient, series, instance number, injury name.
- `test_series_meta.csv` (CSV, 6 rows) — the same series-quality columns for the
  public test sample.

#### CT-Colonography

- `CTColonography_MetaData.csv` (CSV, 3,451 rows) — per-study/series DICOM summary:
  patient id, study date, study and series descriptions, manufacturer, model,
  software version, series UID.
- `TCIA_CT_COLONOGRAPHY_06-22-2015.tcia` (TCIA manifest) — collection key-value
  metadata plus the list of included series UIDs.
- `TCIA_CT_COLONOGRAPHY_06-22-2015/metadata.csv` (CSV, 3,451 series) — TCIA's
  standard series-level metadata: subject/study/series ids, descriptions,
  manufacturer, image count, file location.
- `TCIA-CTC-6-to-9-mm-polyps.xls` (legacy XLS, 69 rows) — polyp annotation table for
  6–9 mm polyps, keyed by TCIA number (a series UID).
- `TCIA-CTC-large-10-mm-polyps.xls` (legacy XLS, 35 rows) — the same for large
  (10 mm) polyps.
- `TCIA-CTC-no-polyp-found.xls` (legacy XLS, 243 rows) — patients with no polyp
  found, keyed by TCIA patient id.

#### AMOS

- `labeled_meta_0000_0599.csv` (CSV, 600 cases) — demographics and scanner metadata
  for the labeled AMOS cases: case id, birth date, sex, age, manufacturer and model,
  acquisition date, site.
- `unlabeled_meta_5000_5399.csv`, `unlabeled_meta_5400_5899.csv`,
  `unlabeled_meta_5900_6199.csv` (CSV, 400 / 500 / 267 cases) — the same columns for
  three unlabeled batches.

#### TCGA-KIRC

- `TCIA_TCGA-KIRC_09-16-2015.tcia` (TCIA manifest) — collection metadata plus the
  list of included series UIDs.
- `TCIA_TCGA-KIRC_09-16-2015/metadata.csv` (CSV, 2,654 series) — TCIA's standard
  series-level metadata.

#### AbdomenCT-1K

Nothing extracted: the distribution's three files — two ReadMe files and a
hidden-test-set id list — are documentation and an id list, excluded at collection
(notes below).

#### HCC-TACE-Seg

- `HCC-TACE-Seg_clinical_data-V2.xlsx` (Excel; 105 patients plus a glossary sheet) —
  per-patient clinical and outcome data: TCIA id, survival intervals and follow-up,
  hepatitis, age, sex, smoking, alcohol, family history.
- `HCC-TACE-Seg_v1_202201.tcia` (TCIA manifest) — collection metadata plus the list
  of included series UIDs.
- `HCC-TACE-Seg_v1_202201/metadata.csv` (CSV, 677 series) — TCIA's standard
  series-level metadata.

#### Mediastinal-Lymph-Node-SEG

- `Mediastinal-Lymph-Node-SEG-VER1-CLINICAL-1.csv` (CSV, 513 rows) — per-series
  clinical table: case, study and series UIDs, patient sex, primary condition.
- `Mediastinal-Lymph-Node-SEG-DA-RAD.tcia` (TCIA manifest) — collection metadata
  plus the list of included series UIDs.
- `Mediastinal-Lymph-Node-SEG-DA-RAD/metadata.csv` (CSV, 1,026 series) — TCIA's
  standard series-level metadata.

#### RAOS

- `RAOS-Real/raos_dataset_clinical_info.xlsx` (Excel, 413 rows) — one row per case:
  sex, contrast phase, image type, organ list.
- `RAOS-Real/boundary_info.csv` (CSV, 413 rows) — per-case boundary information:
  case uuid plus six numbers.
- `RAOS-Real/overlap_with_word.json` (JSON) — a list of serialized mappings from RAOS
  organ-mask file names (`word_*.nii.gz`) to source DICOM series UIDs — the bridge
  between the NIfTI masks and the original scans.

#### CPTAC-CCRCC

- `TCIA-CPTAC-CCRCC_v11_20230818.tcia` (TCIA manifest) — collection metadata plus
  the list of included series UIDs for the CCRCC collection.
- `TCIA-CPTAC-CCRCC_v11_20230818/metadata.csv` (CSV, 727 series) — TCIA's standard
  series-level metadata.
- `CPTAC-RareKidney_v13_20240510.tcia` (TCIA manifest) — the same for the rare
  kidney tumour collection.
- `CPTAC-RareKidney_v13_20240510/metadata.csv` (CSV, 87 series) — TCIA's standard
  series-level metadata.

#### CT-Lymph-Nodes

- `TCIA_CT_Lymph_Nodes_03-31-2023.tcia` (TCIA manifest) — collection metadata plus
  the list of included series UIDs.
- `TCIA_CT_Lymph_Nodes_03-31-2023/metadata.csv` (CSV, 352 series) — TCIA's standard
  series-level metadata.

#### StageII-Colorectal-CT

- `metadata.csv` (CSV, 230 series) — TCIA's standard series-level metadata; the only
  metadata file this dataset ships.

#### Adrenal-ACC-Ki67-Seg

- `Adrenal-ACC-Ki67-Seg_SupportingData_20230522.xlsx` (Excel; 53 patients plus a
  glossary sheet) — per-patient supporting data: age, sex, race, scan phases
  (pre-contrast, venous, delayed), laterality, tumour size, TNM stage.
- `Adrenal-ACC-Ki67-Seg_v1.tcia` (TCIA manifest) — collection metadata plus the list
  of included series UIDs.
- `Adrenal-ACC-Ki67-Seg_v1/metadata.csv` (CSV, 177 series) — TCIA's standard
  series-level metadata.

#### Spine-Mets-CT-SEG

- `Spine-Mets-CT-SEG_Clinical.xlsx` (Excel; 55 cases plus a data-dictionary sheet) —
  per-case clinical data: age, sex, height, weight, BMI, primary cancer, vertebral
  lesion character (blastic / lytic / mixed, fractures).
- `Spine-Mets-CT-SEG_v1_2024.tcia` (TCIA manifest) — collection metadata plus the
  list of included series UIDs.
- `Spine-Mets-CT-SEG_v1_2024/metadata.csv` (CSV, 110 series) — TCIA's standard
  series-level metadata.

#### Prostate-Anatomical-Edge-Cases

- `Prostate-Anatomical-Edge-Cases-May-2023-manifest.tcia` (TCIA manifest) —
  collection metadata plus the list of included series UIDs.
- `metadata.csv` (CSV, 262 series) — TCIA's standard series-level metadata.

#### Pancreas-CT

- `Pancreas-CT-20200910.tcia` (TCIA manifest) — collection metadata plus the list
  of included series UIDs.
- `Pancreas-CT-20200910/metadata.csv` (CSV, 80 series) — TCIA's standard
  series-level metadata.

#### abdomenatlas2.0

Nothing: no metadata files were collected for this dataset — the void described in
§1.4, recorded here from the file side.

**Notes: what is not on this list**

- **DICOM header metadata.** The header-derived fields come from the shared header
  store (`/home/shared_data/CT-Encoder/headers/`, one parquet per tag family), not
  from per-dataset files; they are out of scope here by definition.
- **Excluded files.** Everything the manifest marks `excluded` (with a per-file
  reason): documentation and licenses (12 LICENSE files, ReadMe files, merlin's
  README), merlin's `reports_final.xlsx` and `zero_shot_findings_disease_cls.csv`
  (user decision), rsna2023's `train_dicom_tags.parquet` and `test_dicom_tags.parquet`
  (duplicates of the header store, user decision), CT-Lymph-Nodes' 1,760
  positional-annotation files (user decision), RAOS' training log and debug file, and
  AbdomenCT-1K's ReadMe and id-list files. The rsna2023 `deprecated_files/` rows keep
  their original path prefix (a Phase 2 decision) — filter on it to separate the two
  editions.
- **Not in mixed_v1.** Pediatric-CT-SEG and kits23 were surveyed in Phases 1–2 but
  contribute no cases to mixed_v1, so their files are not listed here.

**Appendix: the 70 inconsistent cases shown in the §2.11 grids — slice-thickness blocks**

One row per case in the §2.11 grid pictures, in the same order: the 67
cases with inconsistent thickness (TCGA-KIRC sorted by Series UID, then Adrenal,
then HCC), then the three single-setting cases appended to grid 3. A
**block** is a run of slices that share one thickness value; the slices are
ordered by instance number (the scanner's own slice numbering), so each block
is one acquisition segment. Columns: Subject ID (the patient), Series UID,
total slices, number of blocks, the length of each block, and the thickness of
each block (mm). Six patients appear more than once (two or three inconsistent
series each); the Series UID tells the rows apart. The last three rows are the
single-setting cases: they vary in KVP (one case) or pitch (two cases), not in
thickness — their thickness is a constant 5.0 mm — so for those rows the block
count, lengths, and values describe the inconsistent attribute instead (KVP in kV;
pitch is unitless), as noted in the value cell. Machine table (the 67 thickness rows
only): `artifacts/phase3_e_thickness_blocks.csv`.

| Subject ID | Series UID | slices | blocks | block lengths | thickness values (mm) |
|---|---|---:|---:|---|---|
| TCGA-CJ-4889 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.148043352132144321283157541189 | 222 | 2 | [174, 48] | [2.5, 5.0] |
| TCGA-CJ-5679 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.161831990656645165791827282506 | 225 | 2 | [188, 37] | [2.5, 5.0] |
| TCGA-CJ-5675 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.196708012852453184827583253931 | 159 | 3 | [34, 44, 81] | [5.0, 7.5, 5.0] |
| TCGA-CJ-5680 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.226208016447340972148280719461 | 125 | 2 | [114, 11] | [7.5, 10.0] |
| TCGA-CJ-6028 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.231460642144187113197871758514 | 425 | 3 | [90, 96, 239] | [2.5, 5.0, 2.5] |
| TCGA-CJ-6028 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.243303083970330359024262384431 | 57 | 2 | [45, 12] | [7.5, 10.0] |
| TCGA-CJ-5679 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.243366330185854824583831318272 | 183 | 3 | [37, 61, 85] | [5.0, 7.5, 5.0] |
| TCGA-CJ-6030 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.269475511105514141264129647588 | 199 | 4 | [32, 74, 83, 10] | [5.0, 7.5, 5.0, 10.0] |
| TCGA-CJ-5672 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.270632072364028141491306081803 | 101 | 2 | [88, 13] | [7.5, 10.0] |
| TCGA-CJ-6028 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.290737518534749979498143148932 | 200 | 3 | [45, 65, 90] | [5.0, 7.5, 5.0] |
| TCGA-CJ-5671 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.291979198519087774298646270922 | 179 | 4 | [27, 69, 73, 10] | [5.0, 7.5, 5.0, 10.0] |
| TCGA-CJ-4873 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.297793755445529288040756827893 | 158 | 3 | [28, 60, 70] | [5.0, 7.5, 5.0] |
| TCGA-CJ-4886 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.301166812623113213268567597302 | 133 | 2 | [125, 8] | [7.5, 10.0] |
| TCGA-CJ-4920 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.333008210049293173077980526587 | 175 | 4 | [28, 61, 73, 13] | [5.0, 7.5, 5.0, 10.0] |
| TCGA-CJ-5672 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.479984746773877794914446531279 | 158 | 3 | [27, 62, 69] | [5.0, 7.5, 5.0] |
| TCGA-CJ-6027 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.655925935886272410899840219078 | 178 | 4 | [27, 69, 72, 10] | [5.0, 7.5, 5.0, 10.0] |
| TCGA-CJ-5677 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.737337658086400670131784130601 | 174 | 3 | [36, 60, 78] | [5.0, 7.5, 5.0] |
| TCGA-CJ-5681 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.886908716370393580886842911331 | 148 | 3 | [26, 59, 63] | [5.0, 7.5, 5.0] |
| TCGA-CW-5581 | 1.3.6.1.4.1.14519.5.2.1.3344.4004.104900772316406542753962896976 | 267 | 2 | [230, 37] | [2.5, 5.0] |
| TCGA-CW-6087 | 1.3.6.1.4.1.14519.5.2.1.3344.4004.313901491344256151823656715649 | 75 | 3 | [20, 31, 24] | [7.0, 5.0, 7.0] |
| TCGA-B0-5812 | 1.3.6.1.4.1.14519.5.2.1.6450.4004.199706364282816188305299930825 | 306 | 2 | [145, 161] | [1.25, 2.5] |
| TCGA-B0-5812 | 1.3.6.1.4.1.14519.5.2.1.6450.4004.231381210939015282325933375121 | 306 | 2 | [145, 161] | [1.25, 2.5] |
| TCGA-B0-5709 | 1.3.6.1.4.1.14519.5.2.1.6450.4004.268852488437330739487958551603 | 82 | 4 | [7, 30, 11, 34] | [7.5, 5.0, 7.5, 5.0] |
| TCGA-B0-5707 | 1.3.6.1.4.1.14519.5.2.1.6450.4004.276489942284860603403754611369 | 104 | 2 | [80, 24] | [5.0, 7.5] |
| TCGA-B0-5696 | 1.3.6.1.4.1.14519.5.2.1.6450.4004.806895749836121844293044459186 | 419 | 2 | [217, 202] | [1.25, 5.0] |
| TCGA-BP-4763 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.116924445937115834216785430097 | 58 | 2 | [51, 7] | [2.5, 3.75] |
| TCGA-BP-4759 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.121242550529009060971522880356 | 97 | 2 | [60, 37] | [2.5, 7.5] |
| TCGA-BP-4347 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.138744892672014637695686564428 | 163 | 3 | [40, 74, 49] | [5.0, 2.5, 5.0] |
| TCGA-BP-5196 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.139525598649189677679466164512 | 216 | 3 | [39, 127, 50] | [5.0, 2.5, 5.0] |
| TCGA-BP-4972 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.141942838709516232071491929295 | 174 | 3 | [44, 89, 41] | [5.0, 2.5, 5.0] |
| TCGA-BP-4349 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.145546701891458852491996919950 | 169 | 2 | [112, 57] | [2.5, 5.0] |
| TCGA-BP-4164 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.158591396500884063202594603422 | 106 | 2 | [70, 36] | [2.5, 7.5] |
| TCGA-BP-5202 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.177209972893455421798793886236 | 130 | 2 | [85, 45] | [2.5, 5.0] |
| TCGA-BP-5180 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.184212564672221425391513536628 | 104 | 2 | [56, 48] | [2.5, 7.5] |
| TCGA-BP-4166 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.188965634630780424135313917488 | 129 | 3 | [76, 41, 12] | [2.5, 5.0, 7.5] |
| TCGA-BP-5200 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.192724893134007718975539581695 | 192 | 3 | [45, 99, 48] | [5.0, 2.5, 5.0] |
| TCGA-BP-4975 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.194410924428278278644088657199 | 170 | 3 | [60, 57, 53] | [5.0, 2.5, 5.0] |
| TCGA-BP-5175 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.197214653500714539230508572098 | 98 | 3 | [14, 55, 29] | [7.5, 2.5, 7.5] |
| TCGA-BP-4994 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.199765611373161685399876540604 | 209 | 3 | [52, 107, 50] | [5.0, 2.5, 5.0] |
| TCGA-BP-4970 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.221242980663584135283864077112 | 130 | 2 | [81, 49] | [2.5, 3.75] |
| TCGA-BP-4169 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.225205445138170942849801974239 | 101 | 3 | [35, 43, 23] | [7.5, 3.75, 7.5] |
| TCGA-BP-4988 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.226294115338817733107184981924 | 213 | 3 | [50, 113, 50] | [5.0, 2.5, 5.0] |
| TCGA-BP-4763 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.227001233594531483910292332435 | 98 | 3 | [31, 36, 31] | [7.5, 5.0, 7.5] |
| TCGA-BP-4782 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.231317822753964862519548151812 | 98 | 2 | [60, 38] | [2.5, 7.5] |
| TCGA-BP-5189 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.237293468914294889373305911207 | 143 | 3 | [18, 75, 50] | [5.0, 2.5, 5.0] |
| TCGA-BP-4766 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.240303483188776012908917142458 | 111 | 2 | [53, 58] | [2.5, 5.0] |
| TCGA-BP-4167 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.242978043020089906118606875375 | 136 | 2 | [60, 76] | [2.5, 7.5] |
| TCGA-BP-4784 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.246194779706651022397961605005 | 149 | 2 | [108, 41] | [2.5, 5.0] |
| TCGA-BP-4781 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.249011003097795853120814529854 | 125 | 2 | [52, 73] | [2.5, 5.0] |
| TCGA-BP-4771 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.254033261465474340586836055905 | 138 | 2 | [83, 55] | [2.5, 3.75] |
| TCGA-BP-4771 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.286155514756651941402002485471 | 236 | 2 | [37, 199] | [5.0, 2.5] |
| TCGA-BP-4971 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.290241696122182437939701520728 | 191 | 3 | [32, 114, 45] | [5.0, 2.5, 5.0] |
| TCGA-BP-5186 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.301493333717122304230164724337 | 175 | 3 | [40, 77, 58] | [5.0, 2.5, 5.0] |
| TCGA-BP-5184 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.305331540724627822833625645485 | 139 | 2 | [88, 51] | [2.5, 5.0] |
| TCGA-BP-4334 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.312840583461716336582592254870 | 108 | 3 | [25, 52, 31] | [5.0, 3.75, 7.5] |
| TCGA-BP-4960 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.327911381835320627418525559965 | 208 | 3 | [46, 102, 60] | [5.0, 2.5, 5.0] |
| TCGA-BP-4770 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.562986138635440658722177213621 | 172 | 3 | [55, 72, 45] | [5.0, 2.5, 5.0] |
| TCGA-BP-4173 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.647439271967573366189516331439 | 114 | 3 | [13, 69, 32] | [7.5, 2.5, 7.5] |
| TCGA-BP-5001 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.658487675861699017918484538847 | 158 | 3 | [51, 61, 46] | [5.0, 2.5, 5.0] |
| TCGA-BP-4351 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.670053114856194586835293097260 | 80 | 2 | [53, 27] | [5.0, 1.25] |
| TCGA-BP-4353 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.693547768050381863822139710168 | 193 | 3 | [40, 109, 44] | [5.0, 2.5, 5.0] |
| TCGA-BP-4775 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.776323998307048394799082446416 | 109 | 2 | [62, 47] | [2.5, 7.5] |
| TCGA-BP-4777 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.842878075401345212450047791149 | 165 | 3 | [57, 51, 57] | [5.0, 2.5, 5.0] |
| TCGA-BP-4774 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.872384255830087330618023615193 | 125 | 2 | [56, 69] | [2.5, 5.0] |
| TCGA-BP-4346 | 1.3.6.1.4.1.14519.5.2.1.9203.4004.950476963866043291325457459057 | 190 | 3 | [45, 99, 46] | [5.0, 2.5, 5.0] |
| Adrenal_Ki67_Seg_003 | 1.3.6.1.4.1.14519.5.2.1.63162353121403060316174937893308760885 | 161 | 2 | [72, 89] | [3.75, 5.0] |
| HCC_002 | 1.3.6.1.4.1.14519.5.2.1.1706.8374.197173974471763845846953652402 | 148 | 2 | [97, 51] | [2.5, 5.0] |
| TCGA-CJ-4923 | 1.3.6.1.4.1.14519.5.2.1.1706.4004.242326377053571875587242326278 | 228 | 2 | [141, 87] | [120, 140] KVP (kV) |
| TCGA-CW-5581 | 1.3.6.1.4.1.14519.5.2.1.3344.4004.167941497928462056666945680188 | 160 | 2 | [60, 100] | [1.35, 0.625] pitch |
| TCGA-CW-6090 | 1.3.6.1.4.1.14519.5.2.1.3344.4004.173947716170983441703845826306 | 167 | 2 | [69, 98] | [1.35, 0.625] pitch |

**Appendix: the 292 orientation-gap cases — middle slice, acquisition plane**

One panel per orientation-gap case (§2.7), in case order: AMOS first, then
AbdomenCT-1K. The panel is the middle slice of the volume in the acquisition
plane (the axial plane the scanner acquired); fixed soft-tissue window
(W:400/L:40); square canvas; titles are case ids. Grids 1 and 2 hold the first
200 AMOS cases; grid 3 holds the last 13 AMOS cases and all 79 AbdomenCT-1K
cases (8 empty slots). These pictures are for manual checking; they do not
decide the orientation.

![Orientation-gap cases, grid 1 of 3](../artifacts/phase3_e_fig_orientation_grid1.png)
![Orientation-gap cases, grid 2 of 3](../artifacts/phase3_e_fig_orientation_grid2.png)
![Orientation-gap cases, grid 3 of 3](../artifacts/phase3_e_fig_orientation_grid3.png)

*Caption: the 292 orientation-gap cases, three grids of 100 panels (grid 3 has
eight empty slots). One panel per case: the middle slice of the volume in the
acquisition plane, fixed soft-tissue window (W:400/L:40), square canvas; titles
are case ids.*

**Appendix: the 161 oblique cases — middle slice of the plane that best shows the
tilt, sorted by tilt**

One panel per oblique case (§2.7), sorted smallest-to-largest tilt: grid 1 holds
the 81 smallest, grid 2 the 80 largest (one empty slot). The panel is the middle
slice of the plane that best shows the case's tilt: for the 117 cases whose row
vector leans toward A/P (rotation about the slice axis) that plane is the
acquisition plane itself, taken as the single middle-instance file; for the 44
cases leaning toward S/I (gantry-like tilt) the acquisition plane is tipped and
hides the tilt, so every slice is read, stacked by instance number, and resliced
to the coronal mid-slice (normal A/P). Fixed soft-tissue window (W:400/L:40);
square canvas; titles are the patient id and the tilt in degrees. The tilt is the
angle of the row vector away from its dominant patient axis; it shows up as the
rotation of the body in the frame, growing from grid 1 to grid 2. These pictures
are for manual checking; they do not decide the orientation.

![Oblique cases, grid 1 of 2](../artifacts/phase3_e_fig_oblique_grid1.png)
![Oblique cases, grid 2 of 2](../artifacts/phase3_e_fig_oblique_grid2.png)

*Caption: the 161 oblique rsna2023 cases, two grids of 81 panels (grid 2 has one
empty slot). One panel per case: the middle slice of the plane that best shows the
tilt — the acquisition plane where that is the best plane, a coronal reslice
otherwise — fixed soft-tissue window (W:400/L:40), square canvas; titles are
patient id and tilt in degrees, sorted smallest tilt first.*

**Source of each table:** every number above is recomputable from the committed artifacts
(`artifacts/phase3_d_case_table.parquet`, `phase3_e_distributions.csv`,
`phase3_e_summary.csv`, `phase3_e_thickness_blocks.csv`). Internal per-phase records:
`docs/phase3_step{B,C,D,V}_*.md` and `docs/phase3_stepE_analysis_output.md`.