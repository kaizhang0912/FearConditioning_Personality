# FearConditioning_Personality
Code for personality subtype identification, fear conditioning neuroimaging analyses, decoder modeling, dynamic functional connectivity, and brain-symptom prediction.
Personality subtype identification using NEO Big Five traits
Neural decoder analysis of conditioned threat and safety responses
Task-evoked activation analysis
Single-trial beta estimation (LSA)
Dynamic functional connectivity (Jackknife FC)
Brain–symptom prediction modeling

GMM_clustering.ipynb
Personality subtype identification using Gaussian Mixture Models (GMM).

Neural_decoder.ipynb
Application of a previously trained fear-network decoder.

GLM.ipynb
Task-related activation analysis using first-level and second-level GLMs.

Single_trial_LSA.ipynb
Least-Squares-All (LSA) single-trial beta estimation.
Each conditioning trial is modeled as an independent regressor within one first-level GLM.

Wrap_single_trial.ipynb
Organizes trial-wise beta maps into condition-specific 4D NIfTI images.

Dynamic_FC.ipynb
Computes trial-level dynamic functional connectivity using the Jackknife Correlation method.

Cross_Validation_Prediction.ipynb
Brain–symptom prediction analysis.
