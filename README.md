# Redox-detecting deep learning for mechanism discernment in multi-redox cyclic voltammograms

## Repository Structure

```
redox-detecting/
├── src/                    # Source code
│   ├── models/            # Neural network models
│   │   ├── fasterRCNN.py  # Faster R-CNN implementation
│   │   ├── resnet1d.py    # 1D ResNet backbone
│   │   └── backbone.py    # Backbone network wrapper
│   ├── data/              # Data handling
│   │   └── data.py        # Dataset and data module
│   ├── utils/             # Utility functions
│   │   ├── utils.py       # General utilities
│   │   ├── plot.py        # Plotting functions
│   │   └── stats.py       # Statistics calculations
│   └── config/            # Configuration
│       └── parameters.py  # Training parameters
├── doc/                   # Documentation and presentations
├── train.py              # Training script
├── test.py               # Testing and evaluation script
├── environment.yml       # Conda environment specification
├── README.md            # This file
└── README_TEST.md       # Testing instructions

```

## Getting Started

For detailed testing instructions, please see [README_TEST.md](README_TEST.md).

