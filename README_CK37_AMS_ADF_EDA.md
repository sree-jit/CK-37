# CK-37 Inhibitor: Geometry Optimization and EDA Workflow

## Overview

This project provides starting-point scripts and preparation guidance for studying a CK-37 inhibitor with AMS/ADF and PLAMS. The workflow covers:

1. Isolated-ligand DFT geometry optimization.
2. Preparation of a protein binding-site cluster in the ligand-bound coordinate frame.
3. Fragment-based single-point interaction analysis / Energy Decomposition Analysis (EDA).
4. Inspection and reporting of the resulting energy contributions.

**Important:** The scripts are templates. PLAMS recipe interfaces, ADF keywords, and result-extraction methods can differ between AMS releases. Verify them against the documentation for your installed version before production use.

## Directory structure

```text
CK37_EDA/
├── ligand.xyz
├── ligand_bound_pose.xyz
├── protein_site.xyz
├── optimize_ck37.py
├── eda_ck37.py
├── README.md
└── Results/
```

### Input files

- `ligand.xyz`: isolated CK-37 inhibitor coordinates for geometry optimization.
- `ligand_bound_pose.xyz`: inhibitor coordinates extracted from the prepared protein–ligand complex.
- `protein_site.xyz`: selected, capped binding-site cluster extracted from the same prepared complex.

For EDA, `ligand_bound_pose.xyz` and `protein_site.xyz` must retain their relative coordinates from the same complex coordinate frame. Do not independently translate, rotate, or optimize the two fragments before the frozen-geometry interaction analysis.

## Requirements

- SCM AMS installation with ADF.
- PLAMS available in the AMS Python environment.
- A working AMS license for the requested calculation.
- Python packages required by the scripts (for example, `pandas` only if you add tabular result export).
- Prepared molecular structures with chemically sensible protonation states, hydrogens, caps, charges, and spin multiplicities.

## Run

Open a Linux terminal and load the AMS environment. Replace the example path with the actual installation path:

```bash
source /path/to/ams2026/amsbashrc
```

Run the geometry optimization from the project directory:

```bash
$AMSBIN/amspython optimize_ck37.py
```

Run the fragment/EDA workflow:

```bash
$AMSBIN/amspython eda_ck37.py
```

The scripts write calculation files under `Results/` as configured in the Python files. Inspect the AMS job directories and output files to confirm that each requested task completed successfully.

## Geometry optimization

`optimize_ck37.py` reads `ligand.xyz` and performs an isolated-ligand DFT geometry optimization using the example PBE/TZP settings.

This isolated-molecule optimization does **not** preserve the experimentally observed protein-bound pose. If the scientific objective is to retain the bound conformation, use an appropriate constrained optimization or QM/MM approach instead.

## Energy Decomposition Analysis

`eda_ck37.py` is intended to treat the inhibitor and protein-site cluster as two fragments at the bound geometry.

Typical EDA terms include:

- Electrostatic interaction (`ΔEelstat`)
- Pauli repulsion (`ΔEPauli`)
- Orbital interaction (`ΔEorb`)

Additional terms or different output conventions may be available depending on the ADF method and AMS release. Use the definitions and signs printed by your actual ADF calculation.

### Essential checks before running EDA

1. Confirm the total charge and spin multiplicity of each fragment.
2. Confirm that the sum of fragment charges matches the total cluster charge.
3. Confirm that both fragments use the same coordinate frame and the intended bound geometry.
4. Cap broken protein bonds consistently and avoid artificial terminal charges.
5. Use consistent functional, basis set, numerical quality, and other electronic settings.
6. Check SCF convergence and inspect the generated ADF input and output.
7. Verify the EDA terms from the actual ADF output; do not assume a result-extraction method exists in every PLAMS release.

## Interpretation cautions

- EDA results depend on the selected fragments, their electronic states, and the geometry.
- A cluster interaction energy is not, by itself, a protein–ligand binding free energy.
- A finite cluster does not capture the complete protein environment, full solvent reorganization, or conformational entropy.
- For comparisons between inhibitor analogues, keep the fragment definition and computational protocol consistent.
- Consider whether dispersion, solvent, retained waters, and nearby ions are important for the binding site.
- EDA-NOCV can further resolve orbital-interaction channels; interpret it together with the corresponding deformation densities and output.

## Troubleshooting

- **AMS environment not found:** Check the path to `amsbashrc` and confirm that `$AMSBIN` is set after sourcing it.
- **Input file not found:** Run the script from the project directory or update the file paths in the script.
- **SCF convergence failure:** Inspect the ADF output, charge, spin, protonation, and initial geometry. Adjust convergence or electronic settings using the installed-version documentation.
- **EDA recipe import or method error:** Check the PLAMS recipe path and API shipped with your AMS version. The recipe and result methods can be version-dependent.
- **Unexpected interaction energy:** Check fragment charges/spins, coordinate alignment, atom caps, and whether the calculation used the intended EDA task.

## Suggested results table

| Inhibitor | Electrostatic (eV) | Pauli (eV) | Orbital (eV) | Total interaction (eV) |
|---|---:|---:|---:|---:|
| CK-37 | — | — | — | — |
| Analogue 1 | — | — | — | — |
| Analogue 2 | — | — | — | — |

Populate this table only with values verified in the corresponding ADF output.

## Documentation

Use the official SCM/AMS documentation for the exact installed release, especially the sections covering:

- ADF Geometry Optimization
- ADF Energy Decomposition Analysis
- ETS-NOCV, if used
- PLAMS fragment-analysis recipes

Official documentation portal: https://www.scm.com/doc/

## Reproducibility record

For each calculation, record:

- AMS version and build
- Functional and basis set
- Numerical quality and SCF convergence settings
- Fragment atom lists, charges, and spin multiplicities
- Protonation and capping choices
- Treatment of solvent, waters, ions, and dispersion
- Geometry source and coordinate preparation steps
- Convergence status and output directory
