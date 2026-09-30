# Phylogenetic CRISPRi

Full-genome CRISPRi knockdown libraries for three enteric bacteria — *Escherichia
coli*, *Enterobacter cloacae* and *Klebsiella pneumoniae* — built with
[Mobile-CRISPRi](https://blog.addgene.org/mobile-crispri-bringing-crispri-to-diverse-bacteria)
and screened against antibiotics to find conditionally essential genes.

Code and data live in the
[main repository](https://github.com/ryandward/phylogenetic_CRISPRi); read counting
uses [barcoder](https://github.com/ryandward/barcoder).

## Protocols, in order

| # | Page | What it produces |
|---|------|------------------|
| 1 | [Purify Mobile-CRISPRi plasmid](1.-Purify-Mobile‐CRISPRi-plasmid-using-a-midiprep-kit) | Plasmid DNA from sJMP5135 / sJMP5136 |
| 2 | [BsaI digestion and insert amplification](2.-BsaI‐Digestion-of-Mobile‐CRISPRi-Plasmid) | Digested vector + guide insert pool |
| 3 | [Transformation](3.-Transformation) | Pooled libraries in *E. coli* WM6026 (sJMP5137–5139) |
| 4.1 | [Mating into *E. coli*](4.1-Mating-into-E.-coli-and-Selecting) | sJMP5142 |
| 4.2 | [Mating into *E. cloacae*](4.2-Mating-into-E.-cloacae-and-Selecting) | *E. cloacae* knockdown library |
| 4.3 | [Mating into *K. pneumoniae*](4.3-Mating-into-K.-pneumoniae-and-Selecting) | *K. pneumoniae* knockdown library |
| 5.1 | [Optidose competition assay (96‐well)](5.1-Optidose-Competition-Assay-%2896%E2%80%90well%29) | Dose window for the competition |
| 5.2 | [Competition assay (overnight cultures)](5.2-Competition-Assay-%28Overnight-Cultures%29) | Pellets for sequencing |
| 6 | [Validating libraries](6.-Validating-Libraries) | Guide counts and fitness calls |

[Checkerboard assay](Protocol:-Checkerboard-Assay) is a standalone drug-interaction
protocol, not part of the numbered series.

## Strains

| ID | Description |
|----|-------------|
| sJMP163 | *E. coli* wildtype recipient |
| sJMP469 | *E. coli* transposase donor |
| sJMP5135 | Mobile-CRISPRi plasmid, promoter I |
| sJMP5136 | Mobile-CRISPRi plasmid, promoter B |
| sJMP5137 | *E. coli* guide library in *E. coli* WM6026 |
| sJMP5138 | *E. cloacae* guide library in *E. coli* WM6026 |
| sJMP5139 | *K. pneumoniae* guide library in *E. coli* WM6026 |
| sJMP5141 | *E. coli* triparental mating mixture |
| sJMP5142 | *E. coli* knockdown library, arrayed glycerol stocks |
