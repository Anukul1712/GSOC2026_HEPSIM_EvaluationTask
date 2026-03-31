# HEPSIM Quark-Gluon Jet Classification

This repository contains the end-to-end Jupyter notebook to analyze the Pythia 8 Quark and Gluon Jets dataset (from Zenodo). The notebook processes 500k jets, applies Lorentz boosts to the jet center-of-mass frame, extracts informative physics observables (invariant mass, jet width, pT-dispersion, and rest-frame isotropy metrics), and evaluates state-of-the-art ML classifiers to distinguish Quarks from Gluons.

## Prerequisites

- **Python Version:** Python 3.13 is recommended.
- **Environment:** Jupyter Notebook / JupyterLab or VS Code with the Jupyter extension.

## Dataset Setup

Before running the notebook, make sure your workspace has the following structure:

```text
HEPSIM/
├── Dataset/
│   ├── QG_jets_10.npz
│   ├── QG_jets_11.npz
│   ├── QG_jets_12.npz
│   ├── QG_jets_13.npz
│   └── QG_jets_14.npz
└── HEPSIM_EVAL_TASK.ipynb
```

The dataset files (`QG_jets_*.npz`) MUST be placed inside the `Dataset` folder relative to the directory where the notebook is running.

## How to Run End-to-End

1. **Open the Notebook:** 
   Open `HEPSIM_EVAL_TASK.ipynb` in VS Code or Jupyter.
2. **Select the Kernel:**
   Select your Python 3.13 environment as the active kernel.
3. **Automatic Dependency Installation:**
   The first cell of the notebook contains the command `%pip install numpy matplotlib scikit-learn torch`. Running this cell will automatically install all required packages into your active kernel.
4. **Run All:**
   Simply click **"Run All"** (or execute cells sequentially). The notebook is completely self-contained and will handle:
   - Data Loading & Exploration
   - Parsing kinematics (pT, rapidity, phi, pdgid)
   - Lab-Frame Feature Engineering (Multiplicity, Jet Width, Mass)
   - Exact Lorentz Boosts to the Jet Center-of-Mass (Rest) Frame
   - Feature Importance Analysis (MDI vs Permutation Importance)
   - Machine Learning Classification (Logistic Regression, k-NN, HistGBT, and PyTorch MLP)

## Expected Outputs

By the end of the notebook execution, you will see:
- Visual distributions of Lab-Frame and Rest-Frame observables.
- Heatmaps of the jet constituents in the rest frame.
- Feature importance bar charts.
- ROC Curves showing classification performance (~0.88 AUC distinguishing quarks from gluons).
