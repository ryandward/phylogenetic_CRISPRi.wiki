# BsaI-Digestion of Mobile-CRISPRi Plasmid

This protocol outlines the steps for the digestion of Mobile-CRISPRi plasmid DNA with BsaI, followed by purification and preparation for vector and insert amplification.

## Plasmid Quantities and Targets

- **sJMP5135 (Promoter I)**: 12 µg for _Klebsiella pneumoniae_.
- **sJMP5136 (Promoter B)**: 24 µg, doubled for _E. coli_ and _E. cloacae_.


### BsaI Digest 5135(B)

| #Reactions | Reagent | Proportion (Actual) | Proportion (Target) | One Reaction Volume | Master Mix Volume | Properties Mass | Properties Conc. | Properties Activity |
|------------|---------|---------------------|---------------------|---------------------|-------------------|-----------------|------------------|---------------------|
| 4          | BsaI-HFv2 (NEB) | 6.25% | 10.00% | 6 µL | 24 µL | 120 U | 20 U/µL | 50 ng/U |
|            | 10X Cutsmart Buffer (NEB) | 10.00% | 10.00% | 9.6 µL | 38.4 µL | - | - | - |
|            | dH<sub>2</sub>O (autoclaved) | 58.75% | - | 56.4 µL | 225.6 µL | - | - | - |
|            | Plasmid DNA (250 ng/µL) | 25.00% | 25.00% | 24 µL | 96 µL | 6000 ng | 250 ng/µL | - |
|            | **Total (No Plasmid)** | - | - | 72 µL | 288 µL | - | - | - |
|            | **Total** | - | - | 96 µL | 384 µL | - | - | - |

### BsaI Digest 5136(I)

| #Reactions | Reagent | Proportion (Actual) | Proportion (Target) | One Reaction Volume | Master Mix Volume | Properties Mass | Properties Conc. | Properties Activity |
|------------|---------|---------------------|---------------------|---------------------|-------------------|-----------------|------------------|---------------------|
| 2          | BsaI-HFv2 (NEB) | 6.25% | 10.00% | 6 µL | 12 µL | 120 U | 20 U/µL | 50 ng/U |
|            | 10X Cutsmart Buffer (NEB) | 10.00% | 10.00% | 9.6 µL | 19.2 µL | - | - | - |
|            | dH<sub>2</sub>O (autoclaved) | 58.75% | - | 56.4 µL | 112.8 µL | - | - | - |
|            | Plasmid DNA (250 ng/µL) | 25.00% | 25.00% | 24 µL | 48 µL | 6000 ng | 250 ng/µL | - |
|            | **Total (No Plasmid)** | - | - | 72 µL | 144 µL | - | - | - |
|            | **Total** | - | - | 96 µL | 192 µL | - | - | - |



### Procedure:
1. **Mix plasmid DNA** with BsaI enzyme thoroughly.
2. **Incubate for 4 hours at 37°C** to ensure complete digestion. (Note: Leave in the incubator).

## Purification
1. **Purify the digested plasmid** using a DNA spin purification kit, splitting the digest between 2 columns (aiming for purification of 5 µg/column).
2. **Elute in 10 µL per column** to collect the purified DNA.

## PCR Concentration Measurement
- **sJMP5135**: 100 ng/µL
- **sJMP5136**: 120 ng/µL

## Amplification of Insert Fragments

### Preparation:
1. **Resuspend pooled oligonucleotides** to 100 nM in 10 mM Tris, pH 8. For example, resuspend 10 pmol lyophilized oligo pool in 100 µL Tris.
2. **Dilute 1:10** in 10 mM Tris, pH 8 to create a 10 nM working stock. Use approximately 1-2 µL as a DNA template per 100 µL PCR (about 100-200 pM).

### PCR Mix for 600 µL Reaction:
- 5X Q5 buffer (NEB): 120 µL
- GC enhancer (NEB): 18 µL
- dNTPs (10 mM): 12 µL
- F primer (10 µM): 30 µL
- R primer (10 µM): 30 µL
- DNA template: 12 µL
- Q5 DNA Polymerase (NEB): 6 µL
- dH2O (autoclaved): 372 µL

### PCR Setup:
- Distribute 100 µL per tube in 6 PCR strip tubes for each library, resulting in 18 tubes and a total volume of 1800 µL.

## Target Organisms and Primers:
- **E. coli**: Forward Primer 1150, Reverse Primer 1151
- **E. cloacae**: Forward Primer 1153, Reverse Primer 1154
- **K. pneumoniae**: Forward Primer 1156, Reverse Primer 1157

_This guide provides a detailed methodology for the BsaI digestion of Mobile-CRISPRi plasmids, including subsequent steps for purification and PCR amplification of insert fragments._

## PCR Program
- **Initial Denaturation**: 98°C for 30 seconds
- **15 Cycles**:
  - **Denaturation**: 98°C for 15 seconds
  - **Annealing**: 56°C for 15 seconds
  - **Extension**: 72°C for 15 seconds
- **Final Extension**: 72°C for 10 minutes
- **Hold**: 10°C (indefinitely)


## PCR Product Purification
Use a DNA spin purification kit to purify the PCR product. Load the column multiple times if needed and elute in 20 µL.

## PCR Product Quantification
Quantify the PCR product using a spectrophotometer or fluorometer.

### Target Organism PCR Concentrations
- E. coli: 25 ng/µL in 20 µL = 500 ng
- E. cloacae: 25 ng/µL in 20 µL = 500 ng
- K. pneumoniae: 31 ng/µL in 20 µL = 620 ng

## Gel Electrophoresis
Run approximately 50 ng of PCR product on a 2-4% agarose gel. Confirm a single 78 bp band.

## Digest PCR Product with BsaI
Prepare the following reaction mix for the PCR product digestion with BsaI:

| Component               | E. coli | E. cloacae | K. pneumoniae |
|-------------------------|---------|-------------|---------------|
| 10X CutSmart buffer     | 10 µL   | 10 µL       | 10 µL         |
| PCR product (~300 ng)   | 12 µL   | 12 µL       | 10 µL         |
| BsaI-HFv2               | 1 µL    | 1 µL        | 1 µL          |
| dH2O                    | 77 µL   | 77 µL       | 79 µL         |
| **Total Volume**        | 100 µL  | 100 µL      | 100 µL        |

Adjust DNA and water volumes based on DNA concentration. Scale reaction so DNA does not exceed 25% of total volume.

## Digestion Incubation
Mix thoroughly and incubate at 37°C for 2 hours. Do not heat inactivate.
