<h1 align="center">Audio Editing with Latent Diffusion</h1>

<p align="center">
  Notebook project exploring instruction-guided audio editing in latent space.
</p>

## Overview

This university exam project explores audio editing with latent diffusion models. The notebook uses audio samples, spectrogram representations and AudioLDM components to study how edit instructions can be represented and learned in latent space.

The project is research-oriented: it is best understood as an experimental notebook that documents a workflow for data loading, latent encoding, conditional model training and evaluation of edited audio representations.

## Key Features

- ESC-50 audio access through Hugging Face Datasets.
- Log-mel spectrogram conversion.
- AudioLDM VAE latent encoding and decoding.
- Synthetic instruction triplets for add, remove and replace editing tasks.
- Conditional U-Net training in latent space.
- Evaluation metrics for reconstruction quality and unwanted changes.

## Repository Structure

- `NN_notebook.ipynb`: cleaned notebook containing the workflow.
- `requirements.txt`: Python dependencies.
- `docs/NN_Presentation.pdf`: original project presentation.

## Installation

```bash
python -m pip install -r requirements.txt
```

## Run

```bash
jupyter notebook NN_notebook.ipynb
```

## Data and Models

The notebook downloads or accesses public resources at runtime:

- ESC-50 through Hugging Face Datasets: `ashraq/esc50`
- AudioLDM through Diffusers: `cvssp/audioldm-s-full-v2`

A CUDA-capable GPU or Colab-style environment is strongly recommended.
