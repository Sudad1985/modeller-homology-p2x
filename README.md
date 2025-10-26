# MODELLER Homology Modelling — P2X Receptors

Production-ready **MODELLER** scripts to build homology models (e.g., P2X receptors) from a template PDB.
Includes alignment, model building, and optional loop refinement — with clean outputs and DOPE scoring.

> Requires a valid MODELLER license and installation. See https://salilab.org/modeller/ for setup.

## 📦 Contents
```
modeller-homology-p2x/
├── README.md
├── align2d.py          # target ↔ template alignment (SALIGN)
├── build_model.py      # homology modelling with DOPE/GA341
├── loop_refine.py      # optional loop refinement on best model
├── target.fasta        # placeholder FASTA for target sequence
├── LICENSE             # MIT
└── .gitignore
```

## 🧰 Requirements
- Python 3.x
- MODELLER (e.g., `modeller` module importable)
- Template structure file, e.g. `template.pdb` (place into this folder)
- Target sequence in `target.fasta`

## 🧪 Quick Start (one-by-one)

1. **Place input files**
   - Put your **template** PDB file as `template.pdb` (or adjust the `TEMPLATE_CODE`)
   - Put your **target** sequence into `target.fasta` (replace the placeholder).

2. **Make the alignment**
   ```bash
   python align2d.py --template-code template --template-pdb template.pdb --target-id target --target-fasta target.fasta
   ```
   This creates:
   - `template.pir` (template sequence from PDB)
   - `target.pir` (target sequence from FASTA as PIR)
   - `target-template.ali` (pairwise alignment for MODELLER)

3. **Build homology models**
   ```bash
   python build_model.py --template-code template --target-id target --nmodels 10
   ```
   Outputs go to `models/`:
   - `target.B999900XX.pdb` (built models)
   - `best_model.pdb` (symlink/copy of the best by DOPE)

4. **(Optional) Refine loops on best model**
   ```bash
   python loop_refine.py --model best_model.pdb --target-id target
   ```
   Refined models land in `loops/`.

## 🧬 Tips
- For membrane proteins, consider trimming flexible/disordered regions before alignment.
- Multiple templates: extend scripts to pass `--template-code` multiple times and load each PDB.
- Symmetry/restraints: you can add custom restraints in `build_model.py` (see MODELLER docs).

## 📚 References
- Šali, A. & Blundell, T. L. "Comparative protein modelling by satisfaction of spatial restraints." JMB (1993).
- MODELLER manual & examples — https://salilab.org/modeller/

---

MIT © You
