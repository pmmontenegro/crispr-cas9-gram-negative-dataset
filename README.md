# CRISPR-Cas9 in non-model Gram-negative bacteria — supplementary dataset

Electronic supplementary dataset for the review on design considerations and principles for
implementing CRISPR-Cas9 genome editing in non-model Gram-negative bacteria.

**Authors:** Pedro Montenegro-Silva, Lucília Domingues
*(Centre of Biological Engineering, University of Minho, Braga, Portugal)*

## Contents

| File | Description |
|---|---|
| `Supplementary_Table_1.xlsx` | The dataset as published with the manuscript (sheets `data mining` and `Notes`). |
| `Supplementary_Table_1.csv` | The `data mining` sheet, UTF-8, for machine reading. |
| `Supplementary_Table_1_notes.csv` | The `Notes` sheet (reading notes). |

## What the dataset contains

A curated compilation of the CRISPR-Cas9 editing systems reported for non-model Gram-negative
bacteria: **109 plasmid records from 62 studies, covering 38 species**. For each system the
dataset records the Cas9 and gRNA modules and how they are regulated, any recombinase module,
plasmid replicon origin, the repair donor (format, homology arm size, assembly route), the sgRNA
cloning route, the transformation method and the plasmid curing strategy.

All quantitative statements in the manuscript's tables and figures are computed from this file.

## How to read it

- **One row per plasmid, grouped by study.** A study that uses three plasmids occupies three rows,
  and all three share the same value in the `#` column.
- **Study-level fields** (types of edits, homology arms, donor, transformation, curing) repeat on
  every row of that study. **Plasmid-level fields** (Cas9, gRNA and recombinase modules) are
  recorded only on the plasmid that actually carries the module.
- **`—` (em dash)** means the module is not carried by that plasmid — it is not a missing value.
- **`none recorded`** in the recombinase column means the study uses no recombinase module at all.
- **Empty cells and `not reported`** mean the information is absent from the source publication.
- **`#` column:** the ID from the screening list. Missing numbers are records that were screened
  but not included.
- **Homology arm sizes** are per arm unless annotated `(total)`.

### Columns

`#` · `Reference` · `Organism species` · `Types of edits` (KO knockout; KI knock-in; PM point
mutation; R replacement; FS frameshift) · `Edit note` · `# Plasmids` · `Plasmid name` ·
`Plasmid origin` · `Cas9 promoter` · `Cas9 regulation` · `spacer promoter` · `gRNA regulation` ·
`Recombinase` · `Recombinase promoter` · `Recombinase regulation` · `Homology arms size` ·
`Donor format` · `Donor assembly` · `sgRNA cloning method` · `Transformation Method` ·
`Plasmid Curing` · `Notes` · `In Tables 1-4`

## Provenance

Every value was read from the source publication and its supplementary material by hand; no field
was filled by an automated rule. Where a source was ambiguous, the reading adopted is recorded in
the dataset's `Notes` column.

## Citation

If you use this dataset, please cite the review article. *(Full citation and DOI to be added on
publication.)*

## License

The dataset is released under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). The underlying publications remain under their own terms.

## Funding

Supported by the Portuguese Foundation for Science and Technology (FCT) through the PhD scholarship
awarded to Pedro Montenegro-Silva ([2021.07153.BD](https://doi.org/10.54499/2021.07153.BD)), and by
the project BC BOOST (COMPETE2030-FEDER-00715800).
