# LAML multi-omics: do mRNA and methylation patterns relate to AML survival?

Integrative analysis of TCGA-LAML (acute myeloid leukemia) with MOFA.

## Question

Do the latent factors that MOFA learns from mRNA expression and DNA methylation relate to overall survival, independent of age?

Follow-up questions answered along the way: what biology do the factors represent (mutations), and does the main factor's survival signal replicate in an independent cohort (Beat AML) and relate to drug response?

Optional extension (not started): do the factors improve survival prediction in held-out patients compared with clinical variables alone?

## Data

UCSC Xena, TCGA LAML cohort: gene expression (HiSeq), DNA methylation (450K), curated survival, and the clinical table. Sources, file names and download links are in [`data/README.md`](data/README.md). Raw and processed data are not committed to this repository.

Cohort: patients present in all three layers with valid survival: 158 (101 deaths, 57 censored), or 146 (90 deaths) when patients with survival time 0 are dropped.

External cohort (validation only): Beat AML 2.0, expression, clinical, mutation and ex vivo drug data (CC-BY-4.0). Files and filters are in [`data/README.md`](data/README.md).

## Pipeline

Run the scripts from the project root, in order; then the notebooks from the `notebooks/` folder.

| Script | What it does | Main output |
|---|---|---|
| `scripts/01_inspect.py` | Prints sample counts, patient overlap and missing values of the raw files | printed report |
| `scripts/02_preprocess.py` | Builds the cohort and cleans mRNA and methylation | `data/processed/*.pkl`, `results/tables/cohort_summary_*.csv` |
| `scripts/03_filter_probes.py` | Removes sex-chromosome and unannotated methylation probes | `methylation_filtered_*.pkl` |
| `scripts/04_clinical.py` | Attaches age, sex, risk group, FAB subtype, white cell count; cross-checks survival times | `data/processed/clinical_*.csv` |
| `notebooks/01_explore.ipynb` | Survival curve, distributions, PCA | `results/figures/` |
| `notebooks/02_mofa.ipynb` | Trains MOFA, reads the factors (variance, clinical variables, top genes/probes), tests each factor against survival with age in the model, robustness checks | `data/processed/mofa/`, `results/tables/mofa_*.csv`, `results/figures/` |
| `notebooks/03_mutations.ipynb` | Tests factors against recurrent mutations (AUC with sign-free strength and bootstrap CI), mutation co-occurrence (Fisher), conditional tests inside NPM1/FLT3/DNMT3A groups, Factor 3 survival with NPM1 (whole cohort and NPM1 strata), mutation survival | `results/tables/mofa_factor_*.csv`, `factor_vs_mutation_conditional.csv`, `factor_cox_by_npm1_stratum.csv`, `mutation_*.csv`, `results/figures/` |
| `notebooks/04_beataml.ipynb` | Builds a 50-gene HOX score from the Factor 3 mRNA weights, checks it in TCGA and Beat AML (gates), tests its survival in Beat AML (adjusted, NPM1 strata, all adults), then its link to ex vivo drug response | `results/tables/beataml_*.csv`, `results/figures/hox_score_*.png`, `beataml_drug_scan.png` |

Zero-time patients (12 deaths with survival time recorded as 0) are handled by `ZERO_TIME_RULE` in `02_preprocess.py`: `floor` keeps them at 1 day (working choice), `drop` removes them (kept for a sensitivity check).

## Environment

One conda environment, called `laml` (Python 3.11), defined in [`environment.yml`](environment.yml):

```bash
conda env create -f environment.yml
conda activate laml
```

To update the file after installing something new: `conda env export --no-builds > environment.yml`, then delete the `prefix:` line at the bottom.

## Status

- Done: data download, cohort, cleaning, probe filtering, clinical table, exploration.
- Done: MOFA on mRNA + methylation (12 factors); factors compared with clinical variables; survival tests per factor with age, then with age + cytogenetic risk; Kaplan-Meier curves; top genes; robustness checks.
- Done: mutation layer (`notebooks/03_mutations.ipynb`): Factor 3 is an NPM1-linked HOX program, Factor 4 goes with RUNX1/TP53, IDH1/IDH2 go with Factor 2.
- Main result: unsupervised multi-omics recovers known AML biology; Factor 3's survival signal holds after age but is explained by cytogenetic risk and NPM1, and does not replicate independently in Beat AML (see [`docs/results_summary.md`](docs/results_summary.md)).
- Done: Beat AML replication (`notebooks/04_beataml.ipynb`, 302 adults, 142 deaths): the HOX score separates NPM1 (AUC 0.96) but is not associated with survival after age, favorable fusions, NPM1 and FLT3-ITD (HR 1.04, 95% CI 0.78-1.38). Drug scan: no drug linked to the score after adjusting for NPM1, FLT3-ITD and age.
- Final reading: a replicated negative result. MOFA rediscovers known AML biology; the HOX program's survival and drug-response signals are not independent of known risk factors. No new marker is claimed.
- Story of the whole project in one document: `LAML multiomics project story.docx` (generated outside the repo; add to `docs/` if wanted).

Decisions, findings and open items: [`docs/project_notes.md`](docs/project_notes.md).
