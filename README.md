# ecoli-onehealth-amr
Comparative analysis of E. coli antimicrobial resistance (AMR) genotypes in hospital vs. nature isolates (n=500 each) from a One Health perspective using NCBI Pathogen Detection data.
# Comparative *E. coli* AMR Genotypes: Hospital vs. Nature (One Health)

A comparative bioinformatics analysis of antimicrobial resistance (AMR) genotypes in **hospital-associated** ($n = 500$) and **nature-derived** ($n = 500$) *Escherichia coli* isolates using **NCBI Pathogen Detection** data, framed around **One Health** surveillance across clinical and environmental settings.

## Key Findings
* **Shared baseline / intrinsic & efflux genes:** High prevalence across both cohorts for core features such as *acrF*, *blaEC*, and *mdtM*, reflecting baseline *E. coli* biology and efflux/intrinsic traits present outside clinical settings.
* **Hospital-enriched acquired resistance genes:** Markedly higher prevalence in hospital isolates for genes such as *blaTEM-1*, *sul1*, *sul2*, and *aph* variants, consistent with clinical antibiotic selection pressure and mobile resistance elements.
* 
 Methodology & Data Cleaning
1. **Cohort assembly:** Compared 500 hospital-associated isolates against 500 nature-derived isolates (1,000 total) from NCBI Pathogen Detection.
2. **Genotype parsing & deduplication:** Split multi-gene strings (semicolon/comma-delimited), normalized genotype calls, and deduplicated per isolate so a gene appearing multiple times in a single isolate is counted once per isolate.
3. **Prevalence calculation:** Computed per-isolate gene prevalence as percentages out of n = 500 for each cohort and generated a side-by-side comparison chart.

## Visual Summary
![Top E. coli Resistance Genes: Hospital vs. Nature](hospital%20vs%20nature%20chart.png)

## One Health Context & Limitations
Comparing clinical and environmental *E. coli* helps distinguish baseline microbial traits from resistance determinants concentrated in healthcare environments. Genotypic detection alone does not confirm phenotypic resistance or full epidemiological/mobile-element context, so findings are best interpreted alongside phenotypic testing and broader metadata.

## Repository Contents
* `colab gene (1).ipynb` — Google Colab workflow for data loading, cleaning/deduplication, prevalence calculation, and plotting.
* `hospital vs nature chart.png` — Side-by-side prevalence comparison chart (Hospital vs. Nature).
