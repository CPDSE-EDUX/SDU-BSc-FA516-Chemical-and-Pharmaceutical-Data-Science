# Track 3: Cheminformatics

How a molecule becomes numbers in the FA516 course: SMILES read and written by hand, what
stereochemistry looks like in a string, the descriptors that summarise a structure, and the
fingerprints that let you ask how similar two compounds are.

This is the track the machine learning in tracks 4 to 6 is fed from.

Assumes tracks 1 and 2.

## Topics

- **SMILES & stereochemistry**: reading & writing SMILES by hand, stereochemistry in SMILES, finding substructures with SMARTS (optional)
- **Molecular descriptors**: what a molecular descriptor is, physicochemical descriptors & drug-likeness, building a descriptor table for a dataset, 3D descriptors & molecular shape (optional)
- **Fingerprints**: what a molecular fingerprint is, Morgan & ECFP fingerprints, measuring molecular similarity with Tanimoto, grouping compounds by similarity (optional)

## The Two Classes

| Class | Covers |
|---|---|
| [1](class/class-exercise-3.1.ipynb) | [SMILES](https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html), stereochemistry and molecular descriptors with [RDKit](https://www.rdkit.org/) |
| [2](class/class-exercise-3.2.ipynb) | Fingerprints, Morgan fingerprints and Tanimoto similarity |

## Material
Video lectures for [FA516 Track 3: Cheminformatics](https://www.youtube.com/playlist?list=PLIqRghx8uhyE) are available online.

For each video there is a short exercise in `prepare/`.

For each 2 h class there is a worksheet in `class/`.
