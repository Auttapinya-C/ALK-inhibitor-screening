# ALK-inhibitor-screening
Python-based cheminformatics workflow for identifying potential ALK inhibitors using ChEMBL and PubChem data.

## Project Overview

This project explores a Python-based cheminformatics workflow to identify potential inhibitors of anaplastic lymphoma kinase (ALK).

Starting with bioactivity data from ChEMBL, compounds were filtered and ranked based on their clinical development phase and potency to select the seed compound. Lorlatinib was selected as the seed compound for a PubChem similarity search using an 85% Tanimoto threshold.

The resulting compounds were processed using Python, including SMILES standardisation, duplicate removal, comparison against the ChEMBL dataset and Lipinski's Rule of Five filtering.

The final workflow prioritised 1,226 potential candidate compounds for further investigation.

### Key Methods
- ChEMBL bioactivity data extraction and cleaning
- Data filtering and compound ranking
- PubChem molecular similarity search
- SMILES standardisation using RDKit
- Structural comparison using canonical SMILES
- Lipinski's Rule of Five filtering
- Molecular property visualisation and comparison

### Key Outcome
A workflow was developed to identify and prioritise 1,226 potential ALK inhibitor candidates from PubChem after structural comparison and drug-likeness filtering.

### Limitations
- Interpret median pChEMBL differences cautiously due to small, uneven sample sizes across phases.
- Relying solely on lorlatinib restricts chemical diversity and misses structurally distinct inhibitors.
- Tanimoto threshold of 85% limits chemical diversity
- Lipinski filtering does not predict ALK activity
- Bioactivity data from ChEMBL may vary between different in vitro assays
- No docking studies or in vivo experimental validation
- Max phase covers all indications, not just ALK, so non-ALK drugs with weak off-target activity (low pChEMBL) may appear.
