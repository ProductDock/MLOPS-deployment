# MLOps Deployment Manifests

This repository  contains deployment manifests for the framework described in a paper:
> **"A GitOps-Driven MLOps Framework: Formalizing Reproducibility and State Transitions in the Machine Learning Lifecycle"**

This repository is managed by the **Management Control Plane** (ArgoCD) and contains the declarative desired state for all execution domains (Dev, Stage, Prod).

To reproduce the environment, this repo must be linked to the following:

[infrastructure](https://github.com/ProductDock/MLOPS-infrastructure) Infrastructure as a code

[telemanom-MLOPS](https://github.com/ProductDock/telemanom-MLOPS) The refactored model logic and DVC-tracked data pipelines.
