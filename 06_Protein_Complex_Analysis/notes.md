# Protein Complex Analysis of KRAS

## Objective
To identify human protein complexes containing KRAS and investigate their composition, biological functions and relevance to cancer-associated signalling pathways.

## Database and Tools
- Complex Portal (EMBL-EBI)
- Microsoft Excel
- Power Query
- UniProt accession: P01116
- Organism: Homo sapiens (9606)


## Data Retrieval
The human complex dataset was downloaded in TSV format for offline analysis.

## Methodology

1. Imported the human complex dataset into Excel using Power Query.
2. Promoted the first row to column headers.
3. Filtered the Expanded participant list column using the KRAS UniProt accession P01116.
4. Retrieved four KRAS-containing protein complexes.
5. Examined complex composition, stoichiometry, biological functions and experimental evidence.
6. Saved the filtered dataset as an Excel workbook.

## Results

Four KRAS-containing complexes were identified.

| Complex ID | Protein complex | Assembly |
|---|---|---|
| CPX-26355 | SHOC2-KRAS-PPP1CA | Heterotrimer |
| CPX-26660 | KRAS-SOS1 | Heterotrimer |
| CPX-26693 | KRAS-RAF1 | Heterotetramer |
| CPX-26694 | KRAS-PIK3CA | Heterodimer |

## Experimental Evidence

All four complexes were annotated with ECO:0000353
(physical interaction evidence used in manual assertion).

| Complex | Evidence source | Reference |
|---|---|---|
| SHOC2-KRAS-PPP1CA | IntAct | EBI-61184315 |
| KRAS-SOS1 | wwPDB | 8BE4 |
| KRAS-RAF1 | IntAct | EBI-22297513 |
| KRAS-PIK3CA | wwPDB | 9C15 |

## Biological Interpretation

- SHOC2-KRAS-PPP1CA facilitates RAF activation through dephosphorylation.
- KRAS-SOS1 regulates KRAS activation through nucleotide exchange.
- KRAS-RAF1 participates in MAPK signalling, regulating cell growth and proliferation.
- KRAS-PIK3CA participates in PI3K signalling, associated with cell survival and growth.

These complexes demonstrate how KRAS participates in multiple cellular signalling mechanisms relevant to cancer biology.

## Cross-Database Integration

Complex Portal provides information about complex composition and biological functions, while IntAct and wwPDB provide supporting interaction and structural evidence.

## Limitations
- The underlying experimental evidence was not independently examined.
- Complex formation in A549 cells or specific effects of the KRAS G12S mutation were not experimentally confirmed.

## Reference

Complex Portal, EMBL-EBI


