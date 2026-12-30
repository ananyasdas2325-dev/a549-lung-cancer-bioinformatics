# Exercise 4: Gene Expression Analysis

## Objective

To investigate the expression changes of KRAS, STK11 and TP53 in A549 lung cancer cells following treatment with BI-2536, fasudil and their combination.

## Databases and tools

- ArrayExpress
- NCBI Gene Expression Omnibus (GEO)
- Microsoft Excel
- Power Query

## Dataset information

- ArrayExpress accession: E-GEOD-60887
- GEO accession: GSE60887
- Platform: GPL16043
- Technology: Affymetrix PrimeView microarray
- Cell line: A549
- Total samples: 12
- Biological replicates: 3 per treatment group
- Treatment duration: 6 hours
- Expression data: log2 RMA signal intensity

## Experimental design

| Treatment group | Concentration | Biological replicates |
|---|---|---|
| Vehicle control | No active drug | 3 |
| BI-2536 | 4 nM | 3 |
| Fasudil | 20 µM | 3 |
| Combined treatment | 4 nM + 20 µM | 3 |

BI-2536 inhibits PLK1, whereas fasudil inhibits ROCK. The experiment investigates gene expression responses to individual and combined inhibition.

## Methodology

1. Downloaded processed expression data from ArrayExpress.
2. Retrieved platform annotation data from GEO.
3. Combined the 12 sample files using Power Query.
4. Filtered platform annotations for KRAS, STK11 and TP53.
5. Merged expression data with platform annotations
   using probe-set identifiers.
6. Retrieved sample metadata from GEO to identify
   treatment groups and biological replicates.
7. Calculated mean log2 expression for each treatment group.
8. Calculated log2 fold changes by subtracting the
   control mean from each treatment mean.
9. Generated a heatmap using conditional formatting
   in Excel.

   ## Results

A total of 13 probe sets were identified across the
three target genes.

| Gene | Probe sets | Expression response |
|---|---|---|
| KRAS | 4 | Increased expression signals across all four probe sets following fasudil treatment |
| STK11 | 1 | Minimal changes across all treatments |
| TP53 | 8 | Predominantly decreased expression signals following individual treatments |

The observed log2 fold changes ranged from -0.408
to +0.308.

## Biological interpretation

KRAS, STK11 and TP53 showed different expression responses to PLK1 and ROCK inhibition.
STK11 expression remained relatively stable, while KRAS and TP53 showed variable responses across different probe sets and treatment conditions.

The results suggest modest transcriptional changes following six hours of drug treatment.

## Limitations

- Statistical significance testing was not performed.
- Different probe sets may produce different expression signals.
- RNA expression does not directly represent protein activity.
- Drug synergy cannot be established from these results.
- Findings from A549 cells cannot be directly generalised
  to human lung tumours.

## References

- ArrayExpress: E-GEOD-60887
  https://www.ebi.ac.uk/biostudies/arrayexpress/studies/E-GEOD-60887

- NCBI GEO: GSE60887
  https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE60887

- Wang et al. (2016). Suppression of KRas-mutant cancer
  through the combined inhibition of KRAS with PLK1
  and ROCK. Nature Communications, 7, 11363.
  PMID: 27193833.

