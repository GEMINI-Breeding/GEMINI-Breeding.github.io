# Genotyping

**Genotyping** holds marker data for your lines and genome-wide association studies (GWAS) of measured traits against those markers.

## Studies

A **study** is one marker set, such as a SNP panel, linked to the experiments whose lines it genotypes. Each card shows:

- the study's size (markers × samples);
- its experiments;
- how many GWAS runs it has, and the latest result;
- thumbnails of its Manhattan plots.

**New study** brings in a marker file: HapMap, VCF, PLINK or CSV. The sample names must match the experiment's line or accession names.

![Genotyping: studies](img/genotyping/ge-list.webp)

## A study

**Overview** shows the study's GWAS runs as tiles, newest first. Each tile gives the trait, the environment (site and season), how many markers pass the Bonferroni threshold, how many lines were tested, and the genomic inflation λ. Open a tile for its plots and strongest markers.

![A study](img/genotyping/ge-study.webp)

## Run a GWAS

**New GWAS** sets up a run, starting from the phenotype:

- **Source data**: the experiment, the trait dataset and the traits to test, picked as in Analyze (grouped by source, one model per trait). Each trait shows how many genotyped lines it has. A trait never checked against field data asks first.
- **Environment**: a site and a season. Each line's values are averaged over every site and season you include; one environment gives a cleaner test.
- **Each line's value**: the mean or the median of its plots and dates. For a trait that changes through the season, test a curve trait instead (saved in *Analyze → Improve a trait → Season curve*: one value per plot, such as the peak or its timing), or pick one season and date.
- With fewer than about 100 genotyped lines, the form and the result warn that the test has little power.
- **Model**: a linear mixed model with a kinship matrix, plus principal components as covariates.
- **QC thresholds**: minor allele frequency, missingness, and how replicates are combined.

![New GWAS](img/genotyping/ge-new.webp)

## A GWAS run

The run page shows:

- a **summary** in plain words (for example *no marker passes the strict threshold*, or *1 marker passes*, with the strongest one), then the model, test, markers and samples before and after QC, principal components used, genomic inflation λ (and whether it is inflated or deflated), and markers passing the Bonferroni, genome-wide and suggestive thresholds;
- the **Manhattan and QQ plots**;
- the **strongest markers**.

**Download sumstats** saves the full results table.

![A GWAS run](img/genotyping/ge-run.webp)

## Import TASSEL results

GWAS runs done in TASSEL (GLM or MLM) can sit beside the app's own. **Import TASSEL results** takes TASSEL's statistics table (for an MLM export, the file ending in `_2.txt`). It draws the same Manhattan and QQ plots.

![Import TASSEL results](img/genotyping/ge-tassel.webp)
