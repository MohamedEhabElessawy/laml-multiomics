# Results summary: MOFA of TCGA-LAML mRNA + methylation, and survival

## Question
Do MOFA factors learned from mRNA and DNA methylation in AML relate to overall survival, independent of age, cytogenetic risk and mutations, and does the main finding replicate in an independent cohort?

## Data and method
- TCGA-LAML (UCSC Xena): 158 patients, 101 deaths; 5,000 most variable genes and 5,000 most variable methylation probes (M-values).
- MOFA (muon), seed 42, 12 factors kept (at least 2% of one layer). Survival: Cox per factor, then nested models with age, cytogenetic risk and NPM1 (likelihood-ratio test). Mutations: gene-level WUSTL calls, 10 genes mutated in at least 10 of 156 patients, 120 factor-gene tests, Benjamini-Hochberg.
- Replication: Beat AML 2.0 (expression only). A 50-gene HOX score (weighted sum of standardized expression, weights from the TCGA Factor 3 mRNA loadings) was checked in TCGA and Beat AML before any Beat AML survival result was read. Primary cohort: 302 de novo adults at diagnosis, 142 deaths. Drugs: 119 inhibitors measured in at least 100 of these patients.

## Findings
1. **The factors recover known AML biology without being given any labels.** Factor 3 is a HOXA/HOXB program shared by mRNA and methylation and goes with NPM1 mutation (AUC 0.95, q about 4e-17); its low end is Favorable-risk and FAB M3 patients. Factor 4 is a stem-like program (CD34, PROM1, HMGA2) high in RUNX1- and TP53-mutated, NPM1-negative patients. IDH1 and IDH2 go with Factor 2.
2. **Factor 3 relates to survival after age, but not beyond risk and NPM1.** HR per SD: 1.37 with age (p 0.005), 1.27 with age + risk (p 0.11), 1.26 with age + risk + NPM1 (CI 0.83-1.91, p 0.28); likelihood-ratio p 0.27.
3. **Mutation survival signals are suggestive only.** TP53 HR 2.71 (q 0.059) and FLT3 HR 1.72 (q 0.097); none reaches q < 0.05.
4. **A hypothesis was refuted.** Factor 1 does not reflect IDH hypermethylation.
5. **NPM1 is the driver of Factor 3.** NPM1 stays strongly linked inside every FLT3 and DNMT3A group (strength 0.93 to 0.96). FLT3 and DNMT3A are linked to Factor 3 only through co-occurrence with NPM1 (NPM1+FLT3 26 patients, OR 6.7; NPM1+DNMT3A 22, OR 5.1). Inside NPM1-mutated patients, FLT3 adds a signal (AUC 0.74, p 0.0049); this was one unplanned test among eight, so it is a hypothesis. NPM1 never co-occurs with RUNX1 or TP53.
6. **Holding NPM1 fixed (TCGA).** In NPM1 wild-type patients (109, 67 deaths) Factor 3 HR 1.46 with age (p 0.027), 1.29 with age + risk (p 0.29). In NPM1-mutated patients (45, 30 deaths) HR 1.26 (0.51-3.15): too few to say anything. Cytogenetic risk, not NPM1, removes most of the signal.
7. **Beat AML replicates the biology, not the survival effect.** The HOX score separates NPM1-positive patients (AUC 0.962; TCGA check: Spearman 0.968 with Factor 3, NPM1 AUC 0.971). Score HR per SD: 1.03 with age, 0.89 with favorable fusion, 1.04 (0.78-1.38, p 0.78) with NPM1 and FLT3-ITD. In NPM1-negative patients (201, 97 deaths) 1.34 with age only (p 0.030), 1.14 (0.84-1.55) after fusion and FLT3-ITD. All adults (426, 239 deaths): 1.04, 0.87, 0.99.
8. **No independent drug-response link.** FLT3 inhibitors were more effective in FLT3-ITD patients (control passed). Simple link to the score: 8 of 119 drugs at q < 0.10; after adjusting for NPM1, FLT3-ITD and age: 0 (smallest q 0.13). Venetoclax, JQ1, OTX-015, entospletinib, azacytidine and cytarabine: adjusted q 0.81 to 0.99. Menin inhibitors are not in the panel.

## What this does and does not show
- The survival signal of the HOX program is largely explained by known clinical and genetic variables, in two cohorts. A small independent effect (HR about 1.2 per SD) cannot be excluded: the adjusted Beat AML interval (0.78-1.38) includes the TCGA estimate.
- This is a replicated negative result and a methods demonstration, not a new marker. The NPM1-HOX link is already well known.
- All results are associations in one cohort; factors come from one training (seed 42) and factor numbers differ between trainings.
- Mutation calls are gene-level (no driver or hotspot information); proportional hazards were not tested; the Beat AML score uses the mRNA side only (no methylation there); Beat AML adjustment for cytogenetics is limited to favorable fusions (ELN2017 is partly defined by NPM1 and FLT3-ITD); drug data are ex vivo, with 120 to 220 patients per drug.

## Next (optional)
Retrain MOFA with two more seeds to check the HOX factor reappears; pathway-level mutation groups (RAS/RTK, cohesin, spliceosome); a cohort with both expression and methylation; repeat the drug analysis with a panel that includes menin inhibitors.
