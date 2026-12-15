# Neural Networks and Deep Learning

Jupyter notebooks covering NumPy fundamentals, logistic regression, shallow neural networks, deep neural networks, and image classification. The notebooks build core operations such as forward propagation, backpropagation, and gradient descent step by step.

## Notebooks

| Notebook | Topics |
| --- | --- |
| `Numpy_ML.ipynb` | NumPy operations used in machine learning, including sigmoid, reshaping, row normalization, and softmax. |
| `1_Logistic_Regression_NN_approach.ipynb` | Logistic regression for cat-versus-non-cat image classification, implemented with a neural-network workflow. |
| `2_NN_one_layer_planar_dataset.ipynb` | A one-hidden-layer neural network for classifying a planar dataset. |
| `3_Deep_NN.ipynb` | Forward propagation, cost computation, backpropagation, and parameter updates for shallow and deep networks. |
| `4_Deep_NN_Image_classification.ipynb` | Deep neural networks for cat-versus-non-cat image classification. |

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib
- h5py
- SciPy
- Pillow
- scikit-learn

Install the packages with:

```sh
python -m pip install numpy matplotlib h5py scipy pillow scikit-learn jupyter
```

The repository does not pin package versions or include an environment file.

## Data

The cat image-classification notebooks expect these HDF5 files:

```text
datasets/train_catvnoncat.h5
datasets/test_catvnoncat.h5
```

These datasets are not included in the repository. Place them in a `datasets/` directory at the repository root before running the relevant notebooks. The planar classification notebook generates its example data in code.

## Running the notebooks

Start Jupyter from the repository root:

```sh
jupyter notebook
```

Open the notebook you want to explore and run its cells in order. The image-classification notebooks require the HDF5 datasets listed above.

## Scope and reproducibility

These notebooks are educational examples rather than a packaged Python library. They do not include a shared command-line interface, automated test suite, or pinned software environment. Record the Python and package versions used if you need to reproduce a particular result.

## Citation and license

No associated publication or citation is identified in the repository files. Add the relevant citation if these notebooks support a publication or course project.

The repository does not include a `LICENSE` file, so reuse and redistribution terms are unspecified. Add a license that reflects the authors’ intent before inviting reuse.
