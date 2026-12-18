# Computational Statistics

Solutions to the three labs of the course with theory written in Markdown/LaTeX, algorithms implemented in Python, and results checked against known targets.

| Lab | Folder | Theme | Exercises |
|-----|--------|-------|-----------|
| Lab 1 | [`TP1`](TP1) | Estimation, simulation, stochastic gradient | Uniform model · Gaussian generators · SGD classifier |
| Lab 2 | [`TP2`](TP2) | Mixtures, EM, importance sampling | Discrete sampling · EM · PMC |
| Lab 3 | [`TP3`](TP3) | MCMC and stochastic EM | SAEM · Gibbs sampler · Metropolis–Hastings |
 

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
├── TP1/
    ├── TP-1.pdf
    ├── EX1.ipynb
    ├── EX2.ipynb
    └── EX3.ipynb
├── TP2/
    ├── TP-2.pdf
    ├── EX1.ipynb
    ├── EX2.ipynb
    ├── EX3.ipynb
    └── data/
├── TP3/
    ├── TP-3.pdf
    ├── EX1.ipynb
    ├── EX2.ipynb
    └── EX3.ipynb
└── README.md
```
