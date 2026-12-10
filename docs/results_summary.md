# Results summary: MOFA of TCGA-LAML mRNA + methylation, and survival

## Question
Do MOFA factors learned from mRNA and DNA methylation in AML relate to overall survival, independent of age, cytogenetic risk and mutations?

## Data and method
- TCGA-LAML (UCSC Xena): 158 patients, 101 deaths; 5,000 most variable genes and 5,000 most variable methylation probes (M-values).
- MOFA (muon), seed 42, 12 factors kept (at least 2% of one layer). Survival: Cox per factor, then nested models with age, cytogenetic risk and NPM1 (likelihood-ratio test). Mutations: gene-level WUSTL calls, 10 genes mutated in at least 10 of 156 patients, 120 factor-gene tests, Benjamini-Hochberg.

## Findings
1. **The factors recover known AML biology without being given any labels.** Factor 3 is a HOXA/HOXB program shared by mRNA and methylation and goes with NPM1 mutation (AUC 0.95, q about 4e-17); its low end is Favorable-risk and FAB M3 patients. Factor 4 is a stem-like program (CD34, PROM1, HMGA2) high in RUNX1- and TP53-mutated, NPM1-negative patients. IDH1 and IDH2 go with Factor 2.
2. **Factor 3 relates to survival after age, but not beyond risk and NPM1.** HR per SD: 1.37 with age (p 0.005), 1.27 with age + risk (p 0.11), 1.26 with age + risk + NPM1 (CI 0.83-1.91, p 0.28); likelihood-ratio p 0.27.
3. **Mutation survival signals are suggestive only.** TP53 HR 2.71 (q 0.059) and FLT3 HR 1.72 (q 0.097); none reaches q < 0.05.
4. **A hypothesis was refuted.** Factor 1 does not reflect IDH hypermethylation.

## What this does and does not show
- The survival signal of the HOX program is largely explained by known clinical and genetic variables. A small independent effect cannot be excluded with 97 to 101 deaths.
- All results are associations in one cohort; factors come from one training (seed 42) and factor numbers differ between trainings.
- Mutation calls are gene-level; FLT3-ITD is probably under-called; proportional hazards were not tested.

## Next (optional)
Beat AML as an independent cohort for Factor 3 on the expression side (no methylation there). Data are public (CC-BY-4.0, `biodev/beataml2.0_data`); survival fields not yet confirmed.
