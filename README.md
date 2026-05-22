# Visual Question Answering (VQA) Project

## Overview

This repository contains implementations and comparisons of Visual Question Answering models. The project includes two versions of VQA models with comprehensive analysis and evaluation.

## Project Structure

```
VQA/
├── vqa-final-v1.ipynb          # VQA Model Version 1 implementation
├── vqa-final-v2.ipynb          # VQA Model Version 2 implementation
├── best-1.pt                   # Trained model weights for Version 1
├── best-2.pt                   # Trained model weights for Version 2
├── VQA_V1_V2_Comparison.tex    # LaTeX document comparing both versions
├── images/                     # Directory containing images for documentation
└── README.md                   # This file
```

## Files Description

### Notebooks
- **vqa-final-v1.ipynb**: First implementation of the VQA model including data loading, model architecture, training, and evaluation.
- **vqa-final-v2.ipynb**: Improved version of the VQA model with enhanced architecture, training procedures, or evaluation metrics.

### Model Checkpoints
- **best-1.pt**: Pre-trained weights for VQA model version 1, ready for inference or fine-tuning.
- **best-2.pt**: Pre-trained weights for VQA model version 2, ready for inference or fine-tuning.

### Documentation
- **VQA_V1_V2_Comparison.tex**: Detailed technical comparison between the two model versions, including architecture differences, performance metrics, and analysis.
- **images/**: Supporting images and visualizations for the project documentation.

## Quick Start

### Requirements
- Python 3.7+
- PyTorch
- Jupyter Notebook
- Additional dependencies as specified in the notebooks

### Running the Models

1. Open the desired notebook in Jupyter:
   ```bash
   jupyter notebook vqa-final-v1.ipynb
   ```
   or
   ```bash
   jupyter notebook vqa-final-v2.ipynb
   ```

2. The notebooks include code for:
   - Loading the pre-trained model weights
   - Running inference on new images and questions
   - Evaluating model performance

## Model Comparison

For a detailed comparison between VQA v1 and v2, refer to `VQA_V1_V2_Comparison.tex`. The document includes:
- Architecture differences
- Performance metrics
- Training procedures
- Results and analysis
