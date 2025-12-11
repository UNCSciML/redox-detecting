# 🧪 Redox-Detecting Deep Learning

<p align="center">
  <strong>Deep Learning for Electrochemical Mechanism Discernment</strong>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-papers">Papers</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a> •
  <a href="#-repository-structure">Repository Structure</a> •
  <a href="#-citation">Citation</a> •
  <a href="#-license">License</a>
</p>

---

## 📖 Overview

This repository contains the implementation of deep learning models for electrochemical data analysis, encompassing three major research contributions in the field of electrochemistry and machine learning. Our work leverages advanced neural network architectures, including Faster R-CNN with 1D ResNet backbones, to automatically detect and classify redox events in cyclic voltammograms and analyze electrochemical impedance spectroscopy data.

### Key Features

- 🔍 **Automated Redox Event Detection**: Detect and classify multiple redox events in cyclic voltammograms using deep learning
- 🎯 **Mechanism Discernment**: Automatically identify electrochemical mechanisms (E, EC, ECE, DISP, etc.) from CV data
- 📊 **Multi-Redox Analysis**: Handle complex voltammograms with multiple overlapping redox events
- 🛠️ **EIS Data Preprocessing**: Optimal data preprocessing pipelines for Electrochemical Impedance Spectroscopy
- 🧠 **State-of-the-art Models**: Implementation of Faster R-CNN with custom 1D ResNet backbone for time-series electrochemical data
- 📈 **Robust Performance**: Handles noisy data and various scan rate conditions

---

## 📚 Papers

This repository implements methods from three peer-reviewed publications:

### 1. Redox-Detecting Deep Learning (2024)
**Hoar, Benjamin B., et al.** "Redox-Detecting Deep Learning for Mechanism Discernment in Cyclic Voltammograms of Multiple Redox Events." *ACS Electrochemistry* 1.1 (2024): 52-62.

- Focus: Multi-redox event detection and mechanism classification
- Method: Faster R-CNN with 1D ResNet backbone
- Key contribution: Simultaneous detection and classification of multiple redox events

### 2. Electrochemical Mechanistic Analysis (2022)
**Hoar, Benjamin B., et al.** "Electrochemical mechanistic analysis from cyclic voltammograms based on deep learning." *ACS Measurement Science Au* 2.6 (2022): 595-604.

- Focus: Single mechanism classification from cyclic voltammograms
- Method: Deep learning-based automated mechanism identification
- Key contribution: End-to-end learning for mechanism discernment

### 3. EIS Data Preprocessing (2025)
**Sun, Jingwen, et al.** "Inquiry into the Appropriate Data Preprocessing of Electrochemical Impedance Spectroscopy for Machine Learning." *The Journal of Physical Chemistry C* 129.2 (2025): 1044-1051.

- Focus: Optimal preprocessing strategies for EIS data
- Method: Systematic investigation of preprocessing techniques
- Key contribution: Guidelines for effective EIS data preparation for ML models

---

## 🚀 Installation

### Prerequisites
- Python 3.10 or higher
- CUDA 10.2 or higher (for GPU support)
- Conda or Miniconda

### Setup Environment

1. Clone the repository:
```bash
git clone https://github.com/UNCSciML/redox-detecting.git
cd redox-detecting
```

2. Create and activate the conda environment:
```bash
conda env create -f environment.yml
conda activate chem
```

3. Verify installation:
```bash
python -c "import torch; print(torch.__version__)"
python -c "import pytorch_lightning; print('PyTorch Lightning installed successfully')"
```

### Dependencies

The environment includes:
- **PyTorch** 1.12.1 with CUDA support
- **PyTorch Lightning** 1.8.4 for training
- **TensorBoard** for visualization
- **NumPy**, **Pandas**, **Matplotlib** for data processing
- **scikit-learn** for metrics and evaluation

For a complete list of dependencies, see [`environment.yml`](environment.yml).

---

## 💻 Usage

### Training Models

Train a redox-detecting model with default parameters:

```bash
python train.py
```

### Testing and Evaluation

Run evaluation on test datasets:

```bash
python test.py
```

For detailed testing instructions and available experiments, see [README_TEST.md](README_TEST.md).

### Configuration

Model and training parameters can be configured in `src/config/parameters.py`. Key parameters include:
- Data directory paths
- Noise magnitude settings
- Scan rate reduction options
- Model architecture hyperparameters
- Training hyperparameters (learning rate, batch size, epochs)

---

## 📁 Repository Structure

```
redox-detecting/
├── src/                    # Source code
│   ├── models/            # Neural network models
│   │   ├── fasterRCNN.py  # Faster R-CNN implementation
│   │   ├── resnet1d.py    # 1D ResNet backbone
│   │   └── backbone.py    # Backbone network wrapper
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

---

## 📄 Citation

If you use this code in your research, please cite the relevant papers:

```bibtex
@article{hoar2024redox,
  title={Redox-Detecting Deep Learning for Mechanism Discernment in Cyclic Voltammograms of Multiple Redox Events},
  author={Hoar, Benjamin B. and others},
  journal={ACS Electrochemistry},
  volume={1},
  number={1},
  pages={52--62},
  year={2024},
  publisher={ACS Publications}
}

@article{hoar2022electrochemical,
  title={Electrochemical mechanistic analysis from cyclic voltammograms based on deep learning},
  author={Hoar, Benjamin B. and others},
  journal={ACS Measurement Science Au},
  volume={2},
  number={6},
  pages={595--604},
  year={2022},
  publisher={ACS Publications}
}

@article{sun2025inquiry,
  title={Inquiry into the Appropriate Data Preprocessing of Electrochemical Impedance Spectroscopy for Machine Learning},
  author={Sun, Jingwen and others},
  journal={The Journal of Physical Chemistry C},
  volume={129},
  number={2},
  pages={1044--1051},
  year={2025},
  publisher={ACS Publications}
}
```

---

## 📧 Contact

For questions, issues, or collaborations, please open an issue on GitHub or contact the maintainers.

---

## 📜 License

This project is licensed under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License** (CC BY-NC-ND 4.0).

See [LICENSE](LICENSE) for full details.

---

## 🙏 Acknowledgments

This work was supported by the UNC School of Science and Mathematics. We thank all contributors and collaborators who made this research possible.

---

<p align="center">
  Made with ❤️ for the electrochemistry and machine learning community
</p>

