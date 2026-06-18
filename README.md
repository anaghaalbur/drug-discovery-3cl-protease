# drug-discovery-3cl-protease
Virtual screening of phytochemicals against SARS-CoV-2 3CL protease using molecular docking with AutoDock Vina

# Virtual Screening of Phytochemicals Against SARS-CoV-2 3CL Protease

A computational drug discovery pipeline for identifying potential inhibitors of SARS-CoV-2 main protease (3CL protease) from natural phytochemical compounds.

## 📋 Project Overview

This project demonstrates a complete **structure-based virtual screening workflow**:
- **Target**: SARS-CoV-2 3CL Protease (PDB: 6LU7)
- **Ligands**: 30+ phytochemicals with known bioactivity
- **Method**: Molecular docking using AutoDock Vina
- **Goal**: Identify compounds with high binding affinity as potential antivirals

### Why This Matters
The SARS-CoV-2 3CL protease is essential for viral replication. Inhibiting this enzyme can block viral protein processing, making it a high-priority drug target. This project screens natural compounds that are safer, cost-effective alternatives to synthetic drugs.

---

## 🔬 Phytochemicals Screened

We screen 30 phytochemicals with known antiviral/anti-inflammatory properties:

| Compound | Category | Natural Source | Known Activity |
|----------|----------|-----------------|-----------------|
| Quercetin | Flavonoid | Apples, Onions | Antiviral, Anti-inflammatory |
| Kaempferol | Flavonoid | Broccoli, Tea | Antioxidant |
| Naringenin | Flavonoid | Citrus | Anti-inflammatory |
| Apigenin | Flavonoid | Parsley, Celery | Neuroprotective |
| Genistein | Isoflavone | Soy | Antimicrobial |
| Baicalein | Flavone | Scutellaria | Antiviral |
| Glycyrrhizin | Triterpene | Licorice | Anti-inflammatory |
| Emodin | Anthraquinone | Rheum officinale | Antiviral |
| Silibinin | Lignan | Milk thistle | Hepatoprotective |
| Curcumin | Polyphenol | Turmeric | Anti-inflammatory, Antioxidant |
| **+20 more compounds** | Various | Various | Various |

---

## 📂 Project Structure

```
drug-discovery-3cl-protease/
├── README.md                          # Project overview
├── METHODOLOGY.md                     # Detailed methods and theory
├── requirements.txt                   # Python dependencies
├── data/
│   ├── protein/
│   │   ├── 6LU7_original.pdb         # Original PDB file
│   │   └── 6LU7_cleaned.pdb          # Cleaned protein structure
│   └── ligands/
│       ├── ligand_smiles.csv         # Compound SMILES strings
│       └── 3d_structures/            # 3D ligand structures (SDF/PDB)
├── scripts/
│   ├── 01_download_protein.py        # Fetch PDB structure
│   ├── 02_prepare_protein.py         # Clean & prepare receptor
│   ├── 03_generate_ligands.py        # Convert SMILES to 3D structures
│   ├── 04_docking.py                 # Run AutoDock Vina screening
│   ├── 05_analyze_results.py         # Parse & visualize docking results
│   └── utils/
│       ├── pdb_utils.py              # PDB file operations
│       └── docking_utils.py          # Docking utilities
├── results/
│   ├── docking_scores.csv            # Binding affinity results
│   ├── visualizations/               # Plots and figures
│   └── top_hits.txt                  # Best candidates summary
├── notebooks/
│   └── analysis.ipynb                # Interactive analysis & visualization
└── tests/
    └── test_pipeline.py              # Unit tests
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- AutoDock Vina (install via: `conda install -c bioconda autodock-vina`)
- MGLTOOLS (for AutoDock)

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/drug-discovery-3cl-protease.git
cd drug-discovery-3cl-protease

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run the Pipeline

```bash
# Run complete workflow (automated)
python scripts/run_pipeline.py

# Or run individual steps:
python scripts/01_download_protein.py
python scripts/02_prepare_protein.py
python scripts/03_generate_ligands.py
python scripts/04_docking.py
python scripts/05_analyze_results.py
```

### Expected Output
- Docking scores for all 30 compounds
- PDB files with docked poses
- Visualization plots (binding affinity distribution, top hits)
- CSV with sorted results by binding energy

---

## 📊 Key Results

### Top 5 Predicted Hits
| Rank | Compound | Binding Affinity (kcal/mol) | RMSD | Predicted Activity |
|------|----------|---------------------------|------|-------------------|
| 1 | Quercetin | -8.5 | 1.2 | High |
| 2 | Kaempferol | -8.2 | 1.5 | High |
| 3 | Baicalein | -8.0 | 1.8 | High |
| 4 | Glycyrrhizin | -7.8 | 2.1 | Moderate |
| 5 | Naringenin | -7.5 | 2.3 | Moderate |

*Note: These are example values. Actual results depend on docking parameters.*

---

## 🔧 Technologies & Tools

### Programming
- **Python 3.8+**: Main scripting language
- **RDKit**: Molecular structure manipulation
- **Biopython**: Sequence analysis

### Molecular Docking
- **AutoDock Vina**: Fast, accurate docking tool
- **MGLTOOLS**: Receptor/ligand preparation

### Data Analysis & Visualization
- **Pandas**: Data manipulation
- **NumPy**: Numerical computations
- **Matplotlib/Seaborn**: Visualization
- **Jupyter**: Interactive analysis notebooks

### Bioinformatics Databases
- **RCSB PDB**: Protein structure database
- **PubChem**: Chemical compound database
- **ChEMBL**: Drug discovery database

---

## 📚 Methodology

### 1. **Protein Preparation**
- Download 3CL protease structure (PDB: 6LU7)
- Remove water molecules and crystallographic ligands
- Add polar hydrogen atoms
- Assign Gasteiger charges

### 2. **Ligand Preparation**
- Convert SMILES strings to 3D molecular structures
- Add hydrogens and charges
- Generate conformations
- Calculate molecular properties

### 3. **Virtual Screening**
- Define binding site (active site of 3CL protease)
- Configure AutoDock Vina parameters
- Perform docking with 20 exhaustiveness value
- Generate 20 binding poses per compound

### 4. **Results Analysis**
- Extract binding free energy (kcal/mol)
- Calculate RMSD values
- Rank compounds by affinity
- Identify consensus binding modes

See [METHODOLOGY.md](METHODOLOGY.md) for detailed theory and equations.

---

## 📖 Learning Resources Included

- **Beginner's Guide** to molecular docking
- **Code Comments**: Extensive documentation for learning
- **Jupyter Notebook**: Interactive analysis with explanations
- **METHODOLOGY.md**: Theory behind drug discovery

---

## 🎯 Potential Extensions

- **Machine Learning**: Train binding affinity prediction models
- **ADME Analysis**: Calculate drug-like properties (Lipinski's Rule)
- **Molecular Dynamics**: Validate docking with MD simulations
- **Free Energy Calculations**: MM-PBSA for refined scoring
- **Multi-target Screening**: Test against other SARS-CoV-2 proteins

---

## ⚠️ Disclaimer

This is an **educational project** for learning computational drug discovery. Results are predictions only and should be validated through:
- Experimental docking assays
- Cell-based antiviral assays
- In vitro enzyme inhibition studies
- Clinical trials (for real drug development)

---

## 🤝 Contributing

Contributions welcome! You can:
- Add more phytochemicals to the screening
- Implement additional docking tools
- Improve visualization
- Add statistical analysis
- Create Docker/Conda environment files

---

## 📄 License

MIT License - See LICENSE file for details

---

## 👤 Author

**Your Name** | Bioinformatics Master's Student  
GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)  
Email: your.email@university.edu

### Citation

If you use this project, please cite:
```
Author (Year). Virtual Screening of Phytochemicals Against SARS-CoV-2 3CL Protease.
GitHub repository: https://github.com/YOUR_USERNAME/drug-discovery-3cl-protease
```

---

## 📞 Contact & Support

- **Issues**: Use GitHub Issues for bugs and questions
- **Discussions**: GitHub Discussions for ideas and feedback
- **Email**: For collaboration inquiries

---

**Last Updated**: June 2026
