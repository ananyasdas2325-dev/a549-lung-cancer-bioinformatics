# Exercise 3: Genomic and Variant Analysis of KRAS

## Objective

To investigate the genomic characteristics, transcript organisation, protein sequence and molecular consequences of the KRAS G12S mutation reported in A549 lung
adenocarcinoma cells.

## Database and tools

- Ensembl
- Ensembl Variant Effect Predictor (VEP)
- Microsoft Excel and Power Query

## Genome assembly

Human GRCh38.p14

## KRAS gene characterisation

| Parameter | Observation |
|---|---|
| Gene symbol | KRAS |
| Gene name | KRAS proto-oncogene, GTPase |
| Ensembl gene ID | ENSG00000133703.16 |
| HGNC ID | HGNC:6407 |
| Organism | Homo sapiens |
| Chromosome | 12 |
| Genomic location | 25,205,246–25,326,473 |
| Strand | Reverse (-1) |
| Genomic length | 121,228 bp |
| Gene biotype | Protein coding |
| Number of annotated transcripts | 30 |

### Biological interpretation

KRAS encodes a small GTPase involved in intracellular signaling that regulates cell growth, proliferation and survival.
The presence of multiple annotated transcripts reflects differences in transcript organization and processing.
The genomic length includes exons and introns and is therefore greater than the mature transcript length.

## Transcript and protein characterisation

The MANE Select transcript was selected as the reference transcript for variant analysis.

| Parameter | Observation |
|---|---|
| Ensembl transcript ID | ENST00000311936.8 |
| Ensembl protein ID | ENSP00000308495.3 |
| cDNA length | 5,306 bp |
| Protein length | 188 amino acids |
| Number of exons | 5 |
| Number of coding exons | 4 |
| Coding sequence length | 567 bp (including stop codon) |
| Protein family | Small GTPase, Ras-type |

### Biological interpretation

The cDNA sequence contains coding and untranslated regions (UTRs). Only the coding sequence is translated into the KRAS protein.
The MANE Select transcript provides a standardized reference for consistent variant interpretation.

## Sequence retrieval and mutation analysis

The reference protein and coding DNA sequences of KRAS were retrieved from Ensembl in FASTA format.

The sequences were examined to identify the molecular change associated with the KRAS G12S mutation reported in A549 cells.

| Parameter | Observation |
|---|---|
| Mutation | G12S |
| Coding DNA change | c.34G>A |
| Protein change | p.Gly12Ser |
| Reference codon | GGT |
| Mutated codon | AGT |
| Reference amino acid | Glycine (G) |
| Mutated amino acid | Serine (S) |
| Substitution type | Transition |
| Mutation type | Missense |
| Protein length after substitution | 188 amino acids |

### Biological interpretation

The substitution of guanine with adenine at coding DNA position 34 changes codon 12 from GGT to AGT, replacing glycine with serine.

This missense mutation changes the amino acid composition without changing the predicted protein length. The G12S mutation can impair KRAS GTP
hydrolysis and promote persistent growth signalling.

## Sequence retrieval and mutation analysis

The reference protein and coding DNA sequences of KRAS were retrieved from Ensembl in FASTA format.

The sequences were examined to identify the molecular change associated with the KRAS G12S mutation reported in A549 cells.

| Parameter | Observation |
|---|---|
| Mutation | G12S |
| Coding DNA change | c.34G>A |
| Protein change | p.Gly12Ser |
| Reference codon | GGT |
| Mutated codon | AGT |
| Reference amino acid | Glycine (G) |
| Mutated amino acid | Serine (S) |
| Substitution type | Transition |
| Mutation type | Missense |
| Protein length after substitution | 188 amino acids |

### Biological interpretation

The substitution of guanine with adenine at coding DNA position 34 changes codon 12 from GGT to AGT, replacing glycine with serine.

This missense mutation changes the amino acid composition without changing the predicted protein length. The G12S mutation can impair KRAS GTP
hydrolysis and promote persistent growth signalling.

## Data preprocessing

VEP results were downloaded in VCF and TSV formats. The TSV file was imported into Microsoft Excel using Power Query. Automatic conversion of EXON and INTRON
values into dates was corrected by preserving their text format.

The processed data was saved as an Excel workbook. The original VCF and TSV files were retained to maintain data integrity and reproducibility.

## Conclusion

The genomic and transcript characteristics of KRAS were investigated using Ensembl. Manual sequence analysis and computational variant annotation identified the molecular consequence of
the KRAS G12S substitution as a missense variant.

The findings demonstrate how a single nucleotide substitution can alter protein composition and potentially affect cellular signalling.

## Limitations

- Reference sequences were used rather than experimentally sequenced A549 DNA.
- Clinical significance cannot be determined from VEP impact classification alone.

## Learning outcomes

- Gene and transcript characterisation
- Protein domain and homology exploration
- FASTA sequence retrieval
- HGVS mutation nomenclature
- VCF and TSV file interpretation
- Computational variant annotation using VEP
- Data preprocessing using Excel and Power Query
- Data integrity and reproducibility

## References

- Ensembl: https://www.ensembl.org/
- Ensembl VEP: https://www.ensembl.org/Tools/VEP
- Cellosaurus: https://www.cellosaurus.org/CVCL_0023
- NCBI ClinVar: https://www.ncbi.nlm.nih.gov/clinvar/variation/12584/

Accessed: 28 December 2026.
