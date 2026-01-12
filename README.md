# Monte-Carlo-Correlation-Modeling-for-Equity-and-Cryptocurrency-Markets
A Monte Carlo framework using manual Cholesky decomposition to model and validate correlation structures in equity and cryptocurrency returns, with a focus on convergence behavior and reproducible quantitative risk analysis.


# Monte Carlo Correlation Modeling for Equity & Crypto Assets

This project implements Monte Carlo simulation techniques to study
correlation structures in equity and cryptocurrency markets.

The work is based on MSc Financial Engineering coursework (Module 2)
and focuses on correlation preservation, convergence behavior, and
the role of linear algebra in financial simulations.

## Key Features
- Student-specific asset selection using seeded randomness
- Manual Cholesky decomposition (no black-box factorization)
- Monte Carlo simulation with increasing sample sizes
- Empirical study of correlation convergence
- Unit-tested, reproducible, and notebook-friendly

## Methods Used
- Log-return modeling
- Correlation matrices
- Cholesky factorization
- Monte Carlo simulation
- Statistical convergence analysis

## Why This Matters
Correlation assumptions sit at the core of portfolio construction,
risk modeling, and stress testing. This project demonstrates how
model behavior changes with sample size and why simulations
must be interpreted carefully.

## Tools
- Python
- NumPy
- Pandas
- PyTest
- Jupyter Notebook
