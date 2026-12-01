# Improved Central Limit Theorem and Bootstrap Approximations for Linear Stochastic Approximation

This repository contains the code and numerical experiments accompanying the paper [*Improved Central Limit Theorem and Bootstrap Approximations for Linear Stochastic Approximation*](https://arxiv.org/abs/2510.12375) by Bogdan Butyrin, Eric Moulines, Alexey Naumov, Sergey Samsonov, Qi-Man Shao, and Zhuo-Song Zhang.

The experiments investigate the finite-sample behavior of Polyak–Ruppert averaged linear stochastic approximation (LSA) with decreasing step sizes, using a synthetic linear regression model.

## Repository contents

| Notebook | Description |
| --- | --- |
| [`lsa_experiments.ipynb`](lsa_experiments.ipynb) | Comparison of confidence intervals based on empirical bootstrap quantiles, Gaussian approximation with bootstrap variance estimates, and the overlapping batch means estimator. Reports empirical coverage probabilities, average interval lengths, and computation times. |
| [`variance_scaling.ipynb`](variance_scaling.ipynb) | Study of the finite-sample variances of the linear approximation and the full averaged LSA estimator, together with the expected conditional bootstrap variance. Uses exact second-moment recursions and Monte Carlo simulations to investigate convergence to the common asymptotic variance. |

## Installation

Python 3.12 is recommended. Clone the repository and install the dependencies:

```bash
git clone https://github.com/BogdanButyrin/Improved_Central_Limit_Theorem_and_Bootstrap_Approximations_for_Linear_Stochastic_Approximation.git
cd Improved_Central_Limit_Theorem_and_Bootstrap_Approximations_for_Linear_Stochastic_Approximation
python -m pip install jupyterlab numpy scipy pandas matplotlib seaborn tqdm ipywidgets numba
```

Launch JupyterLab:

```bash
jupyter lab
```

Open the desired notebook, restart the kernel, and execute its cells in order. Numba is used to accelerate the second-moment calculations and is recommended for long runs.

## Reproducing the numerical experiments

### Confidence intervals

Run `lsa_experiments.ipynb`. The simulation settings, including the sample size, number of independent trajectories, number of bootstrap replicates, and step-size parameters, are specified in the notebook. The full experiments can be computationally expensive.

### Finite-sample variance analysis

Run `variance_scaling.ipynb`. The notebook supports two optional recomputations, which are disabled by default:

| Setting | Default | Description |
| --- | --- | --- |
| `RERUN_LONG_EXACT` | `False` | Set to `True` to recompute the deterministic second-moment results up to a sample size of 100 million. |
| `RERUN_MC` | `False` | Set to `True` to regenerate the Monte Carlo results using 128 independent datasets and 256 bootstrap replicates per dataset. |

With the default settings, the notebook recomputes the shorter exact variance curves and uses the embedded results for the longer deterministic calculations and Monte Carlo simulations. This allows the figures and tables to be regenerated without rerunning the most expensive computations.

The Monte Carlo recomputation requires a C++17 compiler with OpenMP support (GCC on Linux). The compiler can be selected using the `CXX` environment variable, and the number of threads using `OMP_NUM_THREADS`. No C++ compiler is needed for the default execution.

The notebook generates the following files in its working directory:

- `variance_scaling.pdf` — figure showing the finite-sample variance gaps;
- `variance_scaling_checkpoints.csv` — exact and Monte Carlo variance estimates, together with uncertainty estimates at selected sample sizes.

Additional figures and tables are displayed within the notebook.

## Data and reproducibility

All experiments use synthetic data; no external datasets are required. The notebooks specify the data-generating process and the simulation parameters. Data generation and bootstrap sampling in `lsa_experiments.ipynb` use fixed seeds, but some projection directions are drawn using the global NumPy random generator. To obtain repeatable runs, initialize this generator with a fixed seed before executing the experiments. The variance notebook includes the Monte Carlo output used to generate its numerical results. Fresh simulations may exhibit small numerical differences across compilers and computing environments.

## Citation

If you use this code, please cite the accompanying paper:

```bibtex
@article{butyrin2025improved,
  title   = {Improved Central Limit Theorem and Bootstrap Approximations
             for Linear Stochastic Approximation},
  author  = {Butyrin, Bogdan and Moulines, Eric and Naumov, Alexey
             and Samsonov, Sergey and Shao, Qi-Man and Zhang, Zhuo-Song},
  journal = {arXiv preprint arXiv:2510.12375},
  year    = {2025},
  doi     = {10.48550/arXiv.2510.12375}
}
```
