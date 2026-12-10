# Data

Raw and processed data are git-ignored. This file records where each dataset comes from so the project can be reproduced.

## Raw files (`data/raw/`)

All from UCSC Xena, TCGA LAML cohort hub. Downloaded 2026-11-06 (mRNA, methylation, survival) and later (clinical, probe annotation, mutations). The `.gz` files were decompressed and the survival file was renamed. The scripts expect these exact names.

| File in `data/raw/` | Xena dataset | Download URL | Contents |
|---|---|---|---|
| `HiSeqV2` | gene expression RNAseq (IlluminaHiSeq) | https://tcga.xenahubs.net/download/TCGA.LAML.sampleMap%2FHiSeqV2.gz | log2(x+1) RSEM; 20,530 genes x 173 samples |
| `HumanMethylation450` | Illumina Human Methylation 450K | https://tcga.xenahubs.net/download/TCGA.LAML.sampleMap%2FHumanMethylation450.gz | beta values (0-1); 485,577 probes x 194 samples; ~595 MB uncompressed |
| `survival_LAML_survival.txt` | curated survival data | https://tcga.xenahubs.net/download/survival%2FLAML_survival.txt | 200 patients; OS (event), OS.time (days) |
| `TCGA.LAML.sampleMap_LAML_clinicalMatrix` | phenotype / clinical matrix | https://tcga.xenahubs.net/download/TCGA.LAML.sampleMap%2FLAML_clinicalMatrix | 200 patients; age, sex, cytogenetic risk, FAB subtype, blood counts |
| `probeMap_illuminaMethyl450_hg19_GPL16304_TCGAlegacy` | ID/Gene mapping for the 450K array | https://tcga.xenahubs.net/download/probeMap%2FilluminaMethyl450_hg19_GPL16304_TCGAlegacy | 395,985 probes with chromosome and position |
| `TCGA.LAML.sampleMap_mutation_wustl_gene` | somatic mutation (WUSTL), gene level | https://tcga.xenahubs.net/download/TCGA.LAML.sampleMap%2Fmutation_wustl_gene.gz | 0/1 per gene and sample; rows = genes, columns = samples ending in `-03`; 43,784 genes; 156 of the 158 cohort patients have calls |

## External cohort: Beat AML 2.0 (`data/raw/beataml/`, validation only)

Public processed files from the `biodev/beataml2.0_data` GitHub repository (stored with Git LFS, so download the real files, not the ~130-byte pointers), listed at https://biodev.github.io/BeatAML2. Licence CC-BY-4.0. Citation: Bottomly et al., Cancer Cell 2022;40(8):850-864. 805 patients, 942 specimens. The raw sequencing files are controlled access and are not needed.

| File in `data/raw/beataml/` | Contents | Size |
|---|---|---|
| `beataml_wv1to4_clinical.xlsx` | clinical: survival, age, NPM1, FLT3-ITD, ELN2017, karyotype, fusions, specimen type and stage | 0.5 MB |
| `beataml_wes_wv1to4_mutations_dbgap.txt` | exome mutations | 3.7 MB |
| `beataml_waves1to4_sample_mapping.xlsx` | links specimen IDs across data types | small |
| `beataml_waves1to4_norm_exp_dbgap.txt` | normalized RNA-seq expression | 281 MB |
| `beataml_probit_curve_fits_v4_dbgap.txt` | ex vivo drug response (AUC per inhibitor and specimen) | 19 MB |
| drug families table (xlsx) | inhibitor names and target families | small |

Filters used in `notebooks/04_beataml.ipynb`: initial-diagnosis specimen, RNA-seq available, vital status known, `overallSurvival > 0`, NPM1 and FLT3-ITD known, de novo AML, age at least 18, one specimen per patient. Funnel: 942 specimens / 805 patients, then 562, 448, 444 (245 deaths), 318, and 302 adults (142 deaths) in the primary cohort. There is no methylation layer in Beat AML.

## Sample barcode convention

- Patient ID: first 12 characters, e.g. `TCGA-AB-2934`.
- Sample type (characters 14-15): `01`-`09` tumor, `10`-`19` normal. All samples here are `03` (primary blood-derived tumor).

## Processed files (`data/processed/`, generated, not committed)

`<rule>` is `floor` or `drop` (how survival time 0 is handled).

| Script | Files |
|---|---|
| `02_preprocess.py` | `mrna_<rule>.pkl`, `methylation_<rule>.pkl`, `survival_<rule>.csv` (columns: `PatientID`, `Survival`, `Death`) |
| `03_filter_probes.py` | `methylation_filtered_<rule>.pkl` |
| `04_clinical.py` | `clinical_<rule>.csv` |
| `notebooks/02_mofa.ipynb` | `mofa/mofa_model.hdf5`, `mofa/mofa_factors_z.csv`, `mofa/mofa_weights_all.csv` |
| `notebooks/03_mutations.ipynb` | reads `mofa/mofa_factors_z.csv`; writes only to `results/` |
| `notebooks/04_beataml.ipynb` | reads `results/tables/mofa_weights_mrna.csv` (the Factor 3 mRNA weights; git-ignored, regenerate in `02`) and the Beat AML files; writes only to `results/` |

## Cohort sizes

| | floor | drop |
|---|---|---|
| Patients | 158 | 146 |
| Deaths / censored | 101 / 57 | 90 / 56 |
| Genes after cleaning | 19,899 | 19,874 |
| Methylation probes after filtering | 383,572 | 383,623 |

Small result tables (`mofa_*.csv`, `beataml_*.csv`, `factor_*.csv`, `mutation_*.csv`) are committed in `results/tables/`; `mofa_weights_mrna.csv` (1.3 MB, all factors) and the trained model are not.
