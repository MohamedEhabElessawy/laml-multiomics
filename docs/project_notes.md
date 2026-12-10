# Project notes: decisions, findings, open items

Last updated: 2026-12-10

## Decisions

| Decision | Choice | Reason |
|---|---|---|
| Data source | UCSC Xena (HiSeqV2, 450K, curated survival, clinical matrix) | Pre-merged matrices; GDC would need hundreds of per-sample files. Xena legacy data is not GDC-harmonized. |
| Cohort | Patients in all three layers with valid survival; tumor samples only | A model needs the same patients in every layer. |
| Survival time 0 | Working choice: `floor` (keep at 1 day). `drop` kept for a sensitivity check. | The clinical file records `days_to_death = 0` explicitly for 12 of the 13 patients, so the deaths are certain and only the timing is doubtful. The clinical file also reproduces `OS.time` for all 186 patients. |
| Methylation probes | Removed: probes with missing values (92,425 across all samples), unannotated (68), unknown chromosome (35), chrX/chrY (9,691) | Failed probes and sex-chromosome probes are not reliable signal for this question. SNP-affected and cross-reactive probes are not yet removed. |
| Integration method | MOFA (muon / mofapy2) instead of PCA, following ElHarouni et al. | MOFA shows which patterns are shared between layers and which belong to one layer. |
| MOFA input | 5,000 most variable genes and 5,000 most variable probes (variance taken on M-values), `scale_views=True`, 15 starting factors, Gaussian likelihoods, one run (seed 42); a factor is kept if it explains at least 2% of one layer | Equal feature counts and scaled views so neither layer dominates; settings follow the paper where muon allows. |
| MOFA code | Lives in `notebooks/02_mofa.ipynb` (replaces `scripts/05_run_mofa.py`) | The trial notebook already ran on the real data; one implementation, not two. |
| Survival test | One Cox model per factor, alone and with age; factors in SD units; Benjamini-Hochberg across factors. Then a likelihood-ratio test of the factor added to age + cytogenetic risk, on the same patients. | About 100 deaths cannot support 15 predictors in one model; age and cytogenetic risk are the known confounders. |
| Reproducibility | After one training, `RETRAIN = False` in the notebook; all tables and figures come from that one model (seed 42) | Factor numbers and signs change between trainings, so results from different runs cannot be mixed. |
| Mutation layer (2026-12) | Not a MOFA layer. Gene-level WUSTL calls are tested against the finished factors in `notebooks/03_mutations.ipynb` (genes mutated in at least 10 patients; Mann-Whitney, BH over all tests). | Only 10 genes are recurrent in 156 patients; rare genes have no power. Keeps the model unchanged. |
| Mutation analysis details (2026-12) | AUC reported with a sign-free `strength = max(AUC, 1 - AUC)`; Fisher co-occurrence; conditional tests inside the other gene's strata (minimum 5 per group); bootstrap 95% CI (2,000 resamples, separate random generator) for the top 12 pairs | Factor signs are arbitrary; mutations co-occur; small groups need honest uncertainty. |
| Beat AML validation (2026-12) | Score = weighted sum of standardized expression of the top 50 Factor 3 mRNA genes (TCGA weights), standardized within each cohort. Gates written before looking: score must follow Factor 3 and NPM1 in TCGA, and separate NPM1 in Beat AML. Primary cohort: de novo adults at initial diagnosis, one specimen per patient. Adjustment: age, favorable fusion (CBFB-MYH11, RUNX1-RUNX1T1, PML-RARA), NPM1, FLT3-ITD; ELN2017 not used (defined partly by NPM1 and FLT3-ITD). | Beat AML has no methylation, so the MOFA factor cannot be computed; a transparent mRNA score is the stand-in. Rules fixed in advance so the result cannot be bent. |
| Drug response (2026-12) | Ex vivo drug AUC (lower = more sensitive). Drugs measured in at least 100 patients (119). FLT3-inhibitor control first. Main test: OLS of ranked AUC on score with NPM1, FLT3-ITD and age; BH across drugs. Named drugs fixed in advance. | Control proves the matching and direction; adjustment prevents the score from borrowing the FLT3-ITD signal. |
| Scope (2026-11-11) | Simplified to: do the MOFA factors relate to survival, independent of age? | The earlier plan (cross-validated prediction comparison against a clinical baseline) is kept as an optional extension. |

## Findings so far

- Cohort: 158 patients (101 deaths, 57 censored); 146 (90 / 56) without the zero-time patients.
- Median survival 577 days in the 146-patient cohort; about 30% still alive on the plateau after about 1,000 days.
- mRNA: 3,619 of 19,874 genes have a mean log2(RSEM + 1) below 1, so they are barely expressed. No patient has a globally unusual expression level.
- Methylation: beta values are bimodal as expected. Per-patient mean beta runs from 0.438 to 0.64. Five patients are above 0.56: TCGA-AB-2855 (0.640), AB-3009, AB-2966, AB-2849, AB-2877.
- PCA: no outlier patients (farthest 2.9 SD, about 3.2 expected by chance). PC1 + PC2 explain 24% of mRNA and 34% of methylation variation.
- Clinical (146 patients): age 18-88, median 57.5. Cytogenetic risk: Intermediate/Normal 88, Favorable 30, Poor 26, missing 2. FAB subtype M3 (14 patients), M1 34, M4 33, M2 32, M5 14, M0 13, M7 3, M6 2, not classified 1.

### MOFA on the real data (158 patients, seed 42, retrained model; the committed tables come from this run)

- 12 factors explain at least 2% of one layer. Total variance explained: methylation 58%, mRNA 58%.
- Factor 1 is the largest pattern (23% of methylation, 1% of mRNA); it tracks FAB subtype and age, not survival.
- **Factor 3** (shared: 5.7% methylation, 6.1% mRNA): top genes are the HOXA cluster (HOXA3, A5, A6, A7, A9, A10), HOXB6, PRDM16, NKX2-3. It tracks cytogenetic risk, FAB subtype and white cell count very strongly, and age weakly.
- **Factor 4** (shared: 5.3%, 6.3%): top genes CD34, PROM1, HMGA2, CD109, CLEC9A (immature, progenitor-like cells); low end AZU1, APOC2, IRX3, IRX5. It tracks age, cytogenetic risk, FAB subtype and white cell count.
- Survival, one factor at a time. Factor 3: HR 1.45 per SD alone (q = 0.003); with age HR 1.38 (95% CI 1.11-1.71, p = 0.003, q = 0.039); holds without floored patients (p = 0.004) and without M3 patients (p = 0.017). Factor 4: alone q = 0.065, with age p = 0.23, so it mostly reflects age and risk group. No other factor reaches q < 0.10 after age adjustment.
- **Adding cytogenetic risk** (156 patients with age and risk; 99 deaths): Factor 3 HR 1.27 (0.95-1.71), likelihood-ratio p = 0.10, q = 0.41. Its survival signal is not independent of cytogenetic risk in this cohort. The effect shrinks (HR 1.36 with age only on the same patients) but does not vanish; with 99 deaths a modest independent effect cannot be excluded.
- In this cohort, relative to Intermediate/Normal risk, Favorable has HR 0.50 (p = 0.03) and Poor HR 1.24 (p = 0.38), so the risk signal is mostly "Favorable versus the rest".
- Run to run, Factor 3's age-adjusted q moved from 0.10 (first training) to 0.04 (retrained), so borderline findings are sensitive to the random start.

### Mutations vs factors (`03_mutations.ipynb`; 156 of 158 patients have calls, 99 deaths)

- 10 genes are mutated in at least 10 patients: NPM1 (47), FLT3 (43), DNMT3A (38), IDH2 (16), RUNX1 (15), IDH1 (14), TET2 (13), TP53 (12), NRAS (11), CEBPA (11). 120 factor-gene tests, BH over all of them.
- **Factor 3 is an NPM1-linked HOX program**: NPM1 vs Factor 3 AUC 0.95, q about 4e-17. NPM1-wild-type patients split into a high group and a low cluster made of Favorable-risk and FAB M3 patients. FLT3 and DNMT3A also go with Factor 3 (AUC about 0.73), most likely because they co-occur with NPM1.
- **Factor 4** (stem-like): RUNX1 and TP53 high (AUC 0.86, 0.90), NPM1 low (AUC 0.14).
- **IDH1 and IDH2 go with Factor 2** (AUC 0.13, 0.09), not Factor 1. The hypothesis "Factor 1 = IDH hypermethylation" was refuted. Factor 1 shows weaker links to DNMT3A, TET2 and CEBPA. Its meaning is still open.
- CEBPA goes with Factors 7 and 9. Signs of AUC and mean differences are arbitrary (factor signs are arbitrary); only strength and grouping count.
- **Factor 3 survival, 154 patients, 97 deaths:** HR per SD 1.37 (p 0.005) with age; 1.27 (p 0.11) with age + risk; 1.26 (95% CI 0.83-1.91, p 0.28) with age + risk + NPM1. Likelihood-ratio p for Factor 3 added to age + risk + NPM1: 0.27. Its survival signal is explained by cytogenetic risk and NPM1 in this cohort; a small independent effect cannot be excluded.
- **Mutation survival (age + risk):** TP53 HR 2.71 (q 0.059, 12 of 12 died), FLT3 HR 1.72 (q 0.097), IDH2 0.54, TET2 0.52. No gene reaches q < 0.05. NPM1 alone HR 1.34 (p 0.23).
- **Co-occurrence (Fisher):** NPM1+FLT3 26 patients (OR 6.70, p 1.1e-6); NPM1+DNMT3A 22 (OR 5.12, p 3.8e-5); FLT3+DNMT3A 17 (OR 2.86, p 0.011). NPM1 is never mutated together with RUNX1 or TP53 (0 patients each); RUNX1 and TP53 never together.
- **Conditional tests on Factor 3** (strength, p): FLT3 inside NPM1 wild-type 0.51, p 0.94; DNMT3A inside NPM1 wild-type 0.61, p 0.16 and inside NPM1 mutated 0.58, p 0.36; FLT3 inside NPM1 mutated 0.74, p 0.0049 (26 vs 21; one unplanned test among eight, so a hypothesis); NPM1 inside every FLT3 and DNMT3A stratum 0.93 to 0.96. Reading: NPM1 drives Factor 3; FLT3 and DNMT3A are explained by co-occurrence. Because NPM1 never occurs with RUNX1 or TP53, NPM1 as a driver of Factor 4 cannot be separated from them.
- **Bootstrap 95% CI (strength):** NPM1-F3 0.953 (0.916-0.980); IDH2-F2 0.911 (0.863-0.955); CEBPA-F9 0.912 (0.793-0.989); TP53-F4 0.900 (0.843-0.948); RUNX1-F4 0.864 (0.801-0.920); FLT3-F3 0.734 (0.634-0.834). The pairs were chosen after seeing the results and the factors were learned from the same patients, so the intervals are somewhat optimistic.
- **Factor 3 survival inside NPM1 strata (`factor_cox_by_npm1_stratum.csv`):** NPM1 wild-type, 109 patients / 67 deaths: HR 1.46 (1.04-2.04, p 0.027) with age, 1.29 (0.80-2.07, p 0.29) with age + risk. NPM1 mutated, 45 / 30: HR 1.26 (0.51-3.15) with age, 1.28 (0.46-3.58) with age + FLT3; FLT3 term 0.98 (0.42-2.27). Adding NPM1 to the whole-cohort model left the Factor 3 estimate almost unchanged (1.27 to 1.26) but widened the interval, which is collinearity (AUC 0.95), not attenuation. Cytogenetic risk removes most of the signal.
- Limits: gene-level 0/1 calls (no driver/passenger or hotspot information; 0 may mean not called); proportional hazards not tested; tests share patients, so q is approximate. FLT3 is called in 43 of 156 patients (28%), which looks plausible for AML; Beat AML has a dedicated FLT3-ITD column.

### Beat AML replication (`04_beataml.ipynb`)

- Funnel: 942 specimens / 805 patients, then 562 initial-diagnosis patients, 448 with RNA-seq, 444 with survival, NPM1 and FLT3-ITD (245 deaths), 318 de novo, **302 adults (142 deaths)**.
- Score checks in TCGA (Gate 1 passed): Spearman with Factor 3 0.950 / 0.968 / 0.975 and NPM1 AUC 0.964 / 0.971 / 0.971 for 20 / 50 / 100 genes. 50 genes used; 17 of them are HOX genes.
- Beat AML (Gate 2 passed): NPM1 AUC 0.962 (101 of 302 NPM1-positive); FLT3-ITD AUC 0.649 (87 patients).
- **Survival (Cox, HR per SD of score):** age 1.03 (0.87-1.23, p 0.73); + favorable fusion 0.89 (0.73-1.09, p 0.25); + NPM1 and FLT3-ITD 1.04 (0.78-1.38, p 0.78); likelihood-ratio p 0.78.
- NPM1-negative (201, 97 deaths): 1.34 (1.03-1.74, p 0.030) with age, then 1.14 (0.84-1.55, p 0.39) after fusion and FLT3-ITD. NPM1-positive (101, 45 deaths): 1.06 (0.41-2.73), then 1.01 (0.42-2.45). All adults (426, 239 deaths): 1.04 (0.91-1.18), 0.87 (0.75-1.01, p 0.065), 0.99 (0.80-1.22, p 0.91).
- Reading: the biology replicates, the independent survival effect does not (best estimate about 1.0; the interval still includes TCGA's 1.26). The NPM1-negative pattern (about 1.3, then lower) mirrors TCGA's NPM1 wild-type stratum.

### Beat AML drug response

- Control passed: median AUC in FLT3-ITD positive vs negative: quizartinib 110 vs 157, gilteritinib 113 vs 146, crenolanib 176 vs 222, midostaurin 179 vs 208.
- 231 of 302 patients have drug data; 165 drugs matched, 119 with at least 100 patients. Simple link: 8 drugs at q < 0.10 (GSK690693 positive; AT7519, SNS-032, ibrutinib, lenvatinib, dovitinib, cabozantinib, foretinib negative). Adjusted for NPM1, FLT3-ITD and age: 0 drugs (smallest q 0.134, GSK690693; largest |beta| 0.087 on ranked AUC).
- Named in advance (adjusted q): entospletinib 0.81, cytarabine 0.90, azacytidine 0.90, JQ1 0.90, OTX-015 0.99, venetoclax 0.99. Menin inhibitors are not in the panel.

## Overall conclusion

MOFA recovers known AML biology (an NPM1/HOX program replicated in two cohorts, an IDH program, a RUNX1/TP53 versus NPM1 axis). The HOX program's survival and drug-response associations are not independent of known risk factors. A replicated negative result; valuable as a demonstration of rigorous testing, not as a discovery.

## First trial notebook (2026-11-11, superseded)

A first run with 3,000 genes (scanpy) and 5,000 raw-beta probes and one Cox model containing all 15 factors suggested several survival factors. They did not hold up in the corrected analysis (no age adjustment, no multiple-testing correction, about 7 events per variable, in-sample C-index). The 355-day "short versus long term" split was dropped because it labels censored patients as short-term.

## Open items

- Done: separating Factor 3 from risk (mutations notebook), mapping top CpGs to genes (`mofa_top_cpgs.csv`), mutation layer.
- Done: Beat AML external check (both gates passed; survival and drug results above).
- Optional: retrain with two more seeds to check that a HOX-driven factor reappears.
- Exploratory idea: lower `MIN_MUTATED` to 5 and group genes by pathway (RAS/RTK, cohesin, spliceosome) in `03`.
- Factor 1 meaning (not IDH); Factor 11/12 tracks sex.
- SNP and cross-reactive probe filtering: not done. Blast percentage columns: labels unverified, not used.

### Beat AML access check (2026-12-08; all files since downloaded and used)

- Processed Beat AML 2.0 files are in the public GitHub repo `biodev/beataml2.0_data` (licence CC-BY-4.0), listed on https://biodev.github.io/BeatAML2: clinical (`beataml_wv1to4_clinical.xlsx`, 0.5 MB), normalized expression (`beataml_waves1to4_norm_exp_dbgap.txt`, 281 MB), WES mutations (`beataml_wes_wv1to4_mutations_dbgap.txt`, 3.7 MB), drug AUC (`beataml_probit_curve_fits_v4_dbgap.txt`, 19 MB), sample mapping. Files are stored with Git LFS.
- The clinical file turned out to hold survival, NPM1, FLT3-ITD, ELN2017, karyotype and fusions (gate passed). The LFS files had to be downloaded by hand because the clone only contained pointers.
- Raw sequencing files are controlled access (GDC / dbGaP phs001657); the project does not need them.
- Beat AML has no methylation data, so only the mRNA side of Factor 3 can be scored there.

## Stated from background knowledge, not verified

- FAB M3 corresponds to acute promyelocytic leukemia.
- HOXA-cluster expression is high in NPM1-mutated and KMT2A-rearranged AML and low in favorable-risk subtypes (promyelocytic, core-binding-factor); high HOXA9 is generally linked to a poorer outcome. NPM1 link now confirmed in the mutation data (`03_mutations.ipynb`).
- CD34, PROM1 and HMGA2 high expression marks immature, stem-like leukemia cells.
- IDH1/IDH2-mutant AML tends to show hypermethylation (here it goes with Factor 2).
- FLT3-ITD is often missed by exome callers (the 28% FLT3 rate in TCGA looks plausible, so no under-calling is assumed).
- Several multi-kinase inhibitors in the Beat AML panel hit FLT3, which may explain the simple (unadjusted) drug hits.
- Menin inhibitors are aimed at NPM1/KMT2A leukemia; none is in the Beat AML panel.
- NPM1 mutation alone is prognostically favorable mainly without FLT3-ITD.
- `OS.time` is in days.
- The Xena download URLs still resolve.
