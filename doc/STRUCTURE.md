# Project Structure Documentation

This document describes the organization of the redox-detecting repository.

## Directory Layout

```
redox-detecting/
├── src/                    # Source code (all Python modules)
│   ├── models/            # Neural network models and architectures
│   ├── data/              # Data loading and preprocessing
│   ├── utils/             # Utility functions and helpers
│   └── config/            # Configuration and parameters
├── doc/                   # Documentation and presentations
├── train.py              # Main training script
├── test.py               # Testing and evaluation script
├── environment.yml       # Conda environment specification
├── LICENSE               # License file
├── README.md            # Main readme
└── README_TEST.md       # Testing instructions
```

## Module Descriptions

### src/models/
Contains neural network model definitions:
- **fasterRCNN.py**: Faster R-CNN implementation for object detection adapted for 1D cyclic voltammetry data
- **resnet1d.py**: 1D ResNet backbone network for feature extraction
- **backbone.py**: Wrapper for backbone networks

### src/data/
Contains data handling code:
- **data.py**: Dataset classes, data loading, preprocessing, and PyTorch Lightning DataModule

### src/utils/
Contains utility functions:
- **utils.py**: General utility functions for box operations, anchors, ROI pooling, etc.
- **plot.py**: Plotting functions for visualizing data and predictions
- **stats.py**: Statistics calculation for model evaluation

### src/config/
Contains configuration:
- **parameters.py**: Central parameter configuration for training, data paths, and hyperparameters

## Usage

### Training
```bash
python train.py
```

### Testing
```bash
python test.py
```

See README_TEST.md for detailed testing instructions.

## Import Structure

All imports now use the modular structure. For example:
```python
from src.models.fasterRCNN import FasterRCNNwrap
from src.data.data import DetectionDataModule
from src.config.parameters import Parameters
```

## Documentation Folder

The `doc/` folder is designated for:
- Website presentation materials
- Project documentation
- Tutorials and guides
- Figures and visualizations
- API documentation

This keeps documentation separate from source code and makes it easier to maintain both.
