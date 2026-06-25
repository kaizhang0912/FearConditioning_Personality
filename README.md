## Installation guide

### System requirements

The analysis code was developed and tested using Python 3.11 on a Linux workstation. The notebooks are expected to run on macOS, Linux, or Windows systems with a standard scientific Python environment. No GPU or specialized hardware is required for the core statistical analyses. Neuroimaging analyses require sufficient memory to load NIfTI images and ROI-level feature matrices.

Recommended system:

* Operating system: Linux, macOS, or Windows
* Python: 3.10 or 3.11
* Memory: ≥16 GB RAM recommended for neuroimaging analyses
* Hardware: CPU only; GPU is not required

### Clone the repository

```bash
git clone https://github.com/kaizhang0912/FearConditioning_Personality.git
cd FearConditioning_Personality
```

### Create a clean Python environment

Using conda:

```bash
conda create -n fear_personality python=3.11
conda activate fear_personality
```

### Install dependencies

If `requirements.txt` is available:

```bash
pip install -r requirements.txt
```

If `requirements.txt` has not yet been created, install the core dependencies manually:

```bash
pip install numpy pandas scipy scikit-learn statsmodels matplotlib seaborn nibabel nilearn jupyter openpyxl
```

Optional packages used in some workflows:

```bash
pip install joblib
```

For MRI preprocessing, this repository assumes that fMRIPrep-preprocessed outputs are already available. fMRIPrep itself is not required to run the downstream notebooks unless users wish to reproduce preprocessing from raw BIDS data.

### Launch Jupyter

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

### Recommended analysis order

The notebooks are intended to be run in the following order:

1. `GMM_clustering.ipynb`
   Identifies personality-defined subgroups using Gaussian Mixture Modeling of NEO Five-Factor personality profiles.

2. `GLM.ipynb`
   Performs task-related activation analyses for conditioned threat versus safety contrasts.

3. `Neural_decoder.ipynb`
   Applies a previously trained distributed neural threat decoder to block-averaged activation maps.

4. `Single_trial_LSA.ipynb`
   Estimates single-trial beta maps using least-squares-all modeling.

5. `Wrap_signle_trial.ipynb`
   Organizes single-trial beta images into condition-specific 4D images for downstream connectivity analyses.

6. `Dynamic_FC.ipynb`
   Computes task-based dynamic functional connectivity using the jackknife correlation procedure.

7. `Cross_Validation_Prediction.ipynb`
   Performs cross-validated brain–symptom prediction analyses.

### Expected installation time

Installation of the Python environment and dependencies typically takes 5–10 minutes on a standard desktop or laptop computer with internet access.

### Expected run time

Runtime depends on input data size. Analyses based on processed ROI matrices typically run within minutes. Analyses requiring NIfTI image loading, single-trial beta estimation, or dynamic functional connectivity estimation may take substantially longer depending on the number of participants and available CPU/memory.

### Notes on data availability

The raw MRI and questionnaire data used in the manuscript contain human participant information and are not included in this repository. Users should update the file paths in each notebook to point to their local fMRIPrep outputs, behavioral files, ROI masks, and derived feature matrices. A small simulated or de-identified example dataset should be placed under `example_data/` to demonstrate the expected input format.
