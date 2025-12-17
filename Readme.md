## Project Name
Boltz2-based Molecular Simple Toxicity Prediction Model


## Introduction
The Toxicity Prediction Model is a specialized solution designed to maximize efficiency and interpretability in drug discovery by leveraging the powerful molecular representation capabilities of Boltz-2. Moving beyond the mere measurement of binding affinity, this project aims to precisely predict potential toxicity and abnormal chemical reactions that a drug candidate might trigger within the human body at the in silico stage.

When drug candidates are administered to humans, toxicity resulting from unintended biochemical reactions is a leading cause of clinical failure. By applying Transfer Learning to Boltz-2's state-of-the-art geometric deep learning architecture, our model provides the capability to screen the toxicological profiles of compounds well before embarking on expensive physics-based experiments.

Integrating this toxicity prediction model into the drug development pipeline offers several transformative advantages:

> Early Screening: Optimize candidate pools by preemptively excluding compounds with a high probability of inducing toxicity during the in silico phase.

> Cost and Time Reduction: Significantly reduce the immense costs and time required for drug development by minimizing trial and error during clinical and animal testing stages.

> Design Guidance: Provide integrated insights for safer and more effective molecular design by combining toxicity prediction with traditional drug-protein binding affinity models.

## Installation
boltz-main_addTox/boltz-main/toxicity_requirements.txt

Key: 
    Python==3.10+
    PyTorch==2.4.1+cu121
    PyTorch Lightning==2.5.0
    Boltz==2.2.0
    RDKit==2024.03.5

## Model Structure
> BaseModel : Boltz-2 (v2.2.0)
    Feature Dimension : 384
> Prediction Head : 3-Layer Multi_Layer Perceptron (MLP)
    Architecture : 384 -> 256 -> 128 -> 1
    Activation Funtion : ReLU
    Regularization : Dropout (0.3)
> Weight Management Strategy
    Freezing : Key parameters of Boltz2 is "requires_grad=False" to preserving early knowledge
    Selective Fine-tuning : The last layer of the encoder, 'input_embedder', is set to learnable "requires_grad=True" state to proceed with toxicity data specific optimization

## Hyperparameter
> Optimization, Loss
    Intial Learning Rate : 1e-4
    Optimizer : AdamW (Weight Decay : 1e-2)
    Loss Function : Mean Squared Error (MSE)
    Label Transformation : -log10 scale
    Learning Rate Scheduler: ReduceLROnPlateau (Patience: 10, Factor: 0.5)
> Training Controls
    Batch Size: 8
    Precision: 16-mixed (Mixed Precision Training)
    Early Stopping: 20 Epoch
    Gradient Clipping: 1.0
> Data Constraints
    Max Atoms : 256
    Max Tokens : 512
    Distance Range : 2.0Å ~ 22.0Å

## Dataset
Invitrodb (Tox21+Toxcast)

Training Data: train_ready.yaml
Validation Data: val_ready.yaml
Test Data: test_ready.yaml

## Data Preparation
> YAML : Acts as a dataset manifest containing molecular IDs and ground-truth toxicity labels.
> SDF : Contains 3D coordinates and atomic bonding information for each molecule.
> NPZ : Stores pre-processed tensors and MSA information to accelerate training speed and efficiency.

## Train Loss Result
> version 7 : learning rate 1e-4, Best score 9.841
> version 8 : fine-tuning; learning rate 5e-5, Best score 9.778
> version 9 : fine-tuning; learning rate 1e-5, batch size *4, last layer of encoder training, Best score 9.916