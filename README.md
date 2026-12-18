# Computational Statistics

Solutions to the three labs of the course with theory written in Markdown/LaTeX, algorithms implemented in Python, and results checked against known targets.

| Lab | Theme | Exercises |
|-----|-------|-----------|
| [Lab 1](#lab-1--estimation-simulation-and-stochastic-gradient) | Estimation, simulation, stochastic gradient | Uniform model · Gaussian generators · SGD classifier |
| [Lab 2](#lab-2--mixture-models-and-importance-sampling) | Mixtures, EM, importance sampling | Discrete sampling · EM · PMC |
| [Lab 3](#lab-3--mcmc-and-stochastic-em) | MCMC and stochastic EM | SAEM · Gibbs sampler · Metropolis–Hastings |


## Getting started

```bash
pip install numpy scipy matplotlib pandas scikit-learn ucimlrepo
```

Lab 2 (Exercise 2) reads two local files from a `data/` folder:

- `birth_death_tp2_2025.csv`
- `WPP2024_Demographic_Indicators_Medium.csv.gz`

Lab 1 (Exercise 3) downloads the Heart Disease dataset through `ucimlrepo`, so it needs an internet connection.

## Repository layout

```
.
├── lab1/
│   ├── EX1.ipynb
│   ├── EX2.ipynb
│   └── EX3.ipynb
├── lab2/
│   ├── EX1.ipynb
│   ├── EX2.ipynb
│   ├── EX3.ipynb
│   └── data/
├── lab3/
│   ├── EX1.ipynb
│   ├── EX2.ipynb
│   └── EX3.ipynb
└── README.md
```
