# Early-Onset Sepsis Guidelines

A research repository accompanying a systematic review of clinical
practice guidelines and related recommendations for the management of
early-onset neonatal sepsis (EOS).

> **Project note:** This README describes the research project at a high
> level. The repository contents could not be inspected during
> preparation, so the directory names and file descriptions below should
> be checked against the actual repository before publication.

## Overview

Early-onset neonatal sepsis is generally considered infection occurring
during the first 72 hours after birth. Clinical practice guidelines
(CPGs), consensus statements, and good-practice recommendations may
differ in their approaches to risk assessment, diagnostic evaluation,
and clinical management.

This project brings together the materials and analyses used to examine
recommendations for EOS across eligible guidance documents. The review
focuses on the extent to which recommendations agree, where they differ,
and how robust the observed patterns are to analytical choices.

## Objectives

The repository is intended to support:

-   Documentation of the guideline-identification and selection process.
-   Extraction and structured classification of recommendations.
-   Comparison of recommended clinical actions across guidance
    documents.
-   Quantification of inter-guideline agreement using pairwise Jaccard
    similarity.
-   Assessment of uncertainty and robustness using bootstrap,
    permutation, and leave-one-situation-out (LOSO) analyses, where
    applicable.
-   Reproducibility and transparent reporting of the review's analytical
    workflow.

## Scope and terminology

For this review, EOS refers to infection occurring within the first 72
hours after birth. The review's eligibility criteria, population
definitions, clinical situations, and recommendation-coding rules should
be taken from the study protocol and manuscript.

The repository is a research resource. It is **not** a clinical
decision-support tool and must not be used as a substitute for current
local protocols, specialist advice, or clinical judgement.

## Repository contents

The exact file structure should be confirmed and this section updated to
match the repository. A suggested organization is:

``` text
Early-Onset-Sepsis-Guidelines/
├── README.md
├── data/                  # Extracted or analysis-ready research data
├── documents/             # Source guidance documents, where redistribution is permitted
├── scripts/               # Data processing and statistical analysis scripts
├── results/               # Tables, figures, and analytical outputs
└── supplementary/          # Supplementary methods and supporting materials
```

Do not add confidential, restricted, or copyrighted source documents
unless redistribution is permitted. Where appropriate, provide
bibliographic references and links to the original publishers instead.

## Analytical approach

The analyses reported in the accompanying study may include the
following:

### Recommendation coding

Recommendations are organized into clinical situations and comparable
action categories. The interpretation of each coded action depends on
the operational definitions and coding framework documented in the study
materials.

### Pairwise Jaccard similarity

For two sets of recommended actions, the Jaccard similarity is:

\[ J(A,B) = `\frac{|A \cap B|}{|A \cup B|}`{=tex} \]

A value of 0 indicates no shared actions, while a value of 1 indicates
identical action sets. Pairwise values can be summarized across
guideline pairs to describe inter-guideline agreement. The unit of
analysis and aggregation procedure should be taken from the analysis
scripts and manuscript.

### Bootstrap analysis

Bootstrap resampling can be used to estimate the sampling variability
and uncertainty of summary agreement statistics. The resampling unit,
number of replicates, and interval calculation method should be reported
consistently with the implemented analysis.

### Permutation analysis

Permutation testing can assess whether the observed agreement statistic
differs from a reference distribution generated under the specified null
procedure. Interpretation depends on the permutation scheme and the null
hypothesis implemented in the code.

### Leave-one-situation-out sensitivity analysis

LOSO analysis repeats the relevant summary analysis after excluding one
clinical situation at a time. This helps assess whether the overall
findings are disproportionately influenced by any single situation.

## Reproducibility

Before running the analyses:

1.  Clone or download this repository.
2.  Review the scripts and their documented input-file requirements.
3.  Install the software and package versions specified by the project
    (to be documented in a dependency or environment file).
4.  Confirm that input data are stored in the expected locations.
5.  Run the analysis scripts in the order indicated by their comments or
    project documentation.

**Execution instructions:** Add the exact commands, software versions,
random seeds, and expected outputs after checking the scripts in this
repository. They are intentionally not guessed here.

## Data, materials, and availability

Describe here which data are publicly available, which are derived from
published guidance documents, and whether any materials are subject to
publisher copyright or other restrictions. If extracted data are shared,
include the applicable license and explain how the original sources
should be cited.

## Citation

If you use this repository, please cite the associated manuscript:

> **\[Insert the final manuscript citation here, including authors,
> title, journal, year, volume, pages, and DOI when available.\]**

Please also cite the original clinical practice guidelines and source
documents used in any secondary analysis.

## Disclaimer

This repository supports academic research on EOS guidance. It does not
provide patient-specific recommendations, establish a clinical standard
of care, or replace professional medical judgement. Clinical practice
should follow current, locally approved guidance.

## License

**\[Insert the repository license here.\]**

If no license has been selected, the repository contents should be
treated as having no blanket permission for reuse beyond rights provided
by applicable law. Check permissions for third-party documents, figures,
and datasets separately.

## Contact

For questions about the research or repository, please use the contact
information provided in the associated manuscript or the GitHub
repository profile.
