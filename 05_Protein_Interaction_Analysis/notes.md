# Protein–Protein Interaction Analysis of KRAS

## Objective

To investigate experimentally supported direct protein–protein interactions involving human KRAS and understand their potential biological relevance to A549 lung adenocarcinoma cells.

## Database and Tools

- IntAct Molecular Interaction Database
- IntAct Interaction Network Viewer
- UniProt protein identifiers
- MITAB 2.7 data export format

## Search Information

- Search query: P01116
- Target protein: KRAS
- Organism: Homo sapiens
- NCBI Taxonomy ID: 9606

## Methodology

1. Searched IntAct using the human KRAS UniProt accession P01116.
2. Applied the Homo sapiens intra-species filter.
3. Restricted the results to protein–protein interactions.
4. Selected direct interaction as the interaction type.
5. Visualised the filtered molecular interaction network.
6. Examined protein identifiers, MI Scores, detection methods,
   experimental hosts and supporting publication IDs.
7. Exported the interaction network as PNG and the interaction
   dataset in MITAB 2.7 format.

## Filtering Results

| Filtering stage | Interaction entries |
|---|---:|
| Initial KRAS search | 2072 |
| Human–human interactions | 2053 |
| Protein–protein interactions | 2053 |
| Direct interactions | 12 |

## Interaction Network

The filtered network contained six molecular nodes,
including two distinct KRAS entries, four non-KRAS
protein partners and a reported KRAS self-interaction.

The two KRAS entries had different UniProt accessions:
P01116 and P01116-2.

## Interaction Evidence

| Protein | UniProt ID | MI Score | Detection methods |
|---|---|---:|---|
| RAF1 | P04049 | 0.75 | FRET, pull-down |
| PIP5K1A | Q99755 | 0.66 | Anti-bait co-IP, pull-down |
| RASSF2 | P50749 | 0.54 | Pull-down |
| PDE6D | O43924 | 0.44 | AlphaScreen |
## Supporting Experimental Evidence

| Protein | Experimental host | PubMed ID |
|---|---|---|
| RAF1 | Cricetidae sp., in vitro | 20080631, 20802526 |
| PIP5K1A | In vitro | 30194290 |
| RASSF2 | In vitro | 12732644 |
| PDE6D | In vitro | 23698361 |

## Biological Interpretation

- RAF1: Involved in MAPK signalling, cell growth and proliferation.
- PIP5K1A: Involved in membrane lipid metabolism and cellular signalling.
- RASSF2: Associated with tumour suppression and RAS signalling.
- PDE6D: Involved in KRAS trafficking and intracellular localisation.

These interactions illustrate the involvement of KRAS in multiple biological processes beyond cell proliferation.

RAF1 had the highest MI Score among the four investigated partners, followed by PIP5K1A, RASSF2 and PDE6D.

## Limitations

- MI Scores represent supporting evidence, not binding strength.
- Multiple detection methods do not necessarily represent independent publications.
- The direct interaction filter excludes other potentially relevant molecular associations.
- The interactions were not confirmed to be specific to A549 cells or the KRAS G12S mutation.
- The KRAS self-interaction was observed but not investigated in detail.

## References

- IntAct: https://www.ebi.ac.uk/intact/
- UniProt KRAS: https://www.uniprot.org/uniprotkb/P01116
- https://pubmed.ncbi.nlm.nih.gov/20080631/
- https://pubmed.ncbi.nlm.nih.gov/20802526/
- https://pubmed.ncbi.nlm.nih.gov/30194290/
- https://pubmed.ncbi.nlm.nih.gov/12732644/
- https://pubmed.ncbi.nlm.nih.gov/23698361/
