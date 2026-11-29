# Academic help-seeking and additional science instruction in PISA 2025

Analytical code, derived system-level results, coding diagnostics and manuscript display materials for the study **Academic help-seeking and additional science instruction: Attainment, socioeconomic resources, and modality-specific participation in PISA 2025**.

## Study overview

The study examines general self-reported academic help-seeking (the released SELFREG WLE), concurrent science attainment and socioeconomic status (ESCS) in relation to four nonexclusive forms of additional science instruction. The source student file contains 755,721 records from 90 education systems. The psychological models cover 80 systems, with 534,367 common student records in the main paired online comparison. These are cross-sectional conditional associations, not causal effects or direct measures of student-initiated support.

The psychological analyses use survey-weighted linear probability models, ten science plausible values, 80 BRR-Fay replicate weights (Fay coefficient 0.50), Rubin combination, REML random-effects synthesis with Knapp–Hartung inference, and Holm adjustments. The paired contrast is computed within each replicate and plausible value on common student rows, as live online minus recorded/platform.

## Repository contents

| Directory/file | Contents |
|---|---|
| `scripts/` | Original V3 and V4 R analysis scripts; aggregate quality-flag re-synthesis script; Python aggregate consistency check. |
| `V3_outputs/` | Original completed psychological models, separate-modality strict and single-item checks, and main paired results. |
| `V4_outputs/` | Completed hours-validated models, paired alternatives, source coverage, inclusion/exclusion comparisons, coding and model diagnostics. |
| `quality_flags/` | Archived exclusion-of-flagged-systems synthesis and a newly run aggregate consistency log. |
| `manuscript_tables/` | CSV transcriptions of Tables 1–9 as displayed in the integrated manuscript, with a provenance index. These are display values, not additional fitted results. |
| `figures/` | Four manuscript PNG images extracted without resampling, concise captions, and the archived diagnostic forest plot. |
| `MANIFEST.sha256` | SHA-256 checksums of deposited files (excluding the manifest itself). |

The V3 and V4 files retain their original output filenames and are kept in separate folders to avoid accidental overwriting. The archived CSV files in `V4_outputs/` were checked against the latest supplied run files.

## Data access

Obtain the PISA 2025 public-use student file, `CY09_MS_STU_PUF.sav`, from the [OECD PISA 2025 database](https://www.oecd.org/en/data/datasets/pisa-2025-database.html). Download and extract the original ZIP locally. Raw student and school microdata are not included in this repository. Consult OECD's terms of use for the underlying data and questionnaire metadata.

## Re-run the psychological analysis

The archived runs used R 4.6.1 on Windows 11, `haven` 2.5.5 and `metafor` 5.0-1. Full session information is in each output folder. Install the packages if needed:

```r
install.packages(c("haven", "metafor"))
```

From the repository root in RStudio, run the original V3 script:

```r
source("scripts/PISA2025_HelpSeeking_START_V3.R", encoding = "UTF-8")
```

When prompted, select the extracted SAV file (not the ZIP). V3 writes `HELPSEEK_RESULTS_V3` beside the SAV file. Then run V4:

```r
source("scripts/PISA2025_HelpSeeking_REVIEW_V4.R", encoding = "UTF-8")
```

Select the same SAV. V4 writes `HELPSEEK_REVIEW_V4` beside the SAV file. The scripts write incremental checkpoints; use the `99_COMPLETED.txt` marker together with the exclusions and pooled results to assess completion. Preserve prior outputs before rerunning. The exact source download timestamp was not recorded.

For the exclusion-of-flagged-systems synthesis, run:

```r
source("scripts/REML_quality_flags.R", encoding = "UTF-8")
```

Select a copy of `V3_outputs/05_system_estimates.csv`. The script writes `quality_flag_REML.csv` next to the selected copy. It re-synthesizes the main and paired terms after excluding ALB and USA, and after additionally excluding CAN, NLD and NZL. The saved quality-flag results have human-readable specification labels; regenerated outputs use short labels. Small numerical differences from software tolerances are possible.

To verify selected saved aggregate results without accessing microdata or installing R packages, use Python 3:

```sh
python scripts/verify_archived_outputs.py
```

This check verifies 52 validated modality-level rows and 13 validated paired rows against V3, audits the zero-hour skip counts, and checks the saved paired contrasts. It does not refit the underlying models. The deposited log records the successful execution of this check.

## Output guide

| File in V3/V4 outputs | Description |
|---|---|
| `00_index_candidates.csv`, `00_run_info.txt` | Index and analysis/coding settings. |
| `01_variable_metadata.csv`, `02_value_labels.csv`, `03_raw_codes.csv` | Variable labels, response coding and frequency diagnostics. |
| `03b_psych_measure_check.csv` | Available psychological index and alternative item counts. |
| `04_sample_flow.csv` | System-by-analysis sample sizes, weighted receipt and retention. For paired rows, the receipt columns represent the recorded/platform and live-online outcomes, respectively. |
| `05_system_estimates.csv` | System-level estimates (`b`), sampling standard errors (`se`), analysis sample sizes (`n`), and ESCS scaling information. |
| `06_exclusions.csv` | System/model exclusions and reasons. |
| `07_pooled_results.csv` | REML estimates, standard errors, confidence and prediction intervals, heterogeneity, nominal and applicable Holm-adjusted p values. |
| `10_hours_crosscheck.csv` (V4) | Raw participation codes by hours category, system and modality; counts and summed final weights. |
| `11_source_coverage.csv` (V4) | Source-to-analysis coverage and retention. |
| `12_included_excluded.csv` (V4) | Available-value weighted characteristics by inclusion status. |
| `99_sessionInfo.txt`, `99_COMPLETED.txt` | Software environment and completion marker. |

The main psychological terms are `help_additive` (M1), `help_x_escs` and `help_x_science` (M2). The main four-modality family has 12 tests; each paired specification has a three-test family. Blank/NA adjusted p values should not be interpreted as significant or as zero. Estimates are expressed in percentage points per stated predictor unit. The strict 1/2 rule changes the analysis population; the single item is a shared-source alternative, not independent validation.

## Reproducibility scope and limitations

The original V3 and V4 scripts and completed run outputs provide a route to rerun the core psychological analyses using the original public-use student file. In preparing this archive, the saved aggregate results were checked; the full microdata models were not rerun. The earlier allocation gradients and school-context analyses (manuscript Tables 6–8 and Figure 4) are retained only as manuscript-level reported summaries and an image. The original scripts and complete underlying system estimates for those legacy analyses are not available in this archive, so those analyses cannot be independently reconstructed from it. The manuscript figures are archived display images, not all regenerated from plotting source code. No student-level records, manuscript draft, reviewer comments or personal correspondence are included. This repository is not a substitute for the underlying OECD dataset.

## Citation and reuse

Please cite the associated article when bibliographic details are available and acknowledge OECD PISA 2025 as the data source. The authors should confirm the code and derived-material license before public release; this archive does not grant rights to redistribute OECD source data or imply an open-source license that has not been selected.
