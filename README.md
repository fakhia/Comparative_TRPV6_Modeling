# TRPV6_Ligand_Analysis

**Comparative Analysis of TRPV6–Ligand Interactions for Targeted Cancer Therapy**  
A computational pipeline to analyze interactions between TRPV6 (a calcium-selective ion channel) and small-molecule ligands (e.g., Curcumin, CIS22A) using membrane-protein modeling in Python and Colab.

---

## **Project Overview**

TRPV6 is a membrane protein implicated in calcium signaling and cancer progression. This project provides a **computational framework** to:

- Load and visualize the TRPV6 structure.
- Prepare multiple ligands and center them in the binding pocket.
- Compute distances between ligands and hydrophobic/membrane-facing residues.
- Generate barplots, heatmaps, and hydrophobic interaction scores for comparative analysis.
- Highlight top interacting residues in 3D for visualization.

> This workflow is fully implemented in **Google Colab**, making it easy to reproduce and adapt.

---

## **Features**

1. **Protein and ligand visualization** in 3D using `py3Dmol`.  
2. **Automatic ligand placement** in predicted binding pockets.  
3. **Hydrophobic interaction analysis** and scoring for multiple ligands.  
4. **Publication-ready figures**: barplots and heatmaps.  
5. **Top-contact residues visualization** in 3D.  
6. Fully **Colab-ready**: no local installation required.

---

## **Installation & Requirements**

This project runs fully on **Google Colab**. Required packages:

```bash
pip install biopython py3Dmol matplotlib seaborn
# Comparative_TRPV6_Modeling
