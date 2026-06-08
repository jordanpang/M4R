# M4R: Dimensionality Reduction and Representation Learning

Code for my Year 4 MSci research project (Imperial College London, MATH70050).
The notebooks explore and compare linear and nonlinear dimensionality-reduction
methods, including principal component analysis (PCA), kernel PCA, autoencoders,
and neighbour-embedding methods such as t-SNE, across a range of datasets.

## Notebooks

| File | Description |
|------|-------------|
| `olivetti_ae_experiments.ipynb` | Autoencoder experiments on the Olivetti faces dataset: overfitting, architecture sensitivity, and learning-rate sensitivity. |
| `olivetti_visual_experiments.ipynb` | Visual reconstruction and eigenface comparisons on Olivetti faces. |
| `baldi_hornik_ozone.ipynb` | The Baldi and Hornik linear-autoencoder / PCA equivalence, illustrated on the ozone dataset. |
| `M4R_ozone.ipynb` | PCA of the ozone dataset: scree plot, component loadings, and PC rank trace. |
| `KPCA_motivation.ipynb` | Kernel PCA motivation: a concentric-circles feature map, and PCA versus kernel PCA on MNIST. |
| `kpca_experiments.ipynb` | Kernel PCA experiments across the dry bean, rice, and seeds datasets. |
| `M4R_beans.ipynb` | Dry Bean dataset: PCA, kernel PCA (RBF, polynomial, sigmoid, linear), and t-SNE. |
| `avila_embedding_comparison.ipynb` | Comparison of dimensionality-reduction methods on the Avila dataset. |
| `avila_perplexity_sweep.ipynb` | t-SNE perplexity sweep on the Avila dataset. |
| `chapter4_datasets.ipynb` | Embedding comparisons across several datasets (BloodMNIST, bankruptcy, mice protein, and others). |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebooks in VS Code (with the Jupyter extension) or in JupyterLab
(`pip install jupyterlab`, then `jupyter lab`). Generated figures are written to
the `figures/` directory.

A few notebooks were originally written in Google Colab; their Drive-mount cell is
guarded so that it runs on Colab and is skipped when running locally.

## Environment

Developed with Python 3 on macOS (Apple Silicon). Exact package versions are
pinned in `requirements.txt`.
