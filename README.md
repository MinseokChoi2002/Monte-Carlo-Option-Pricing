# Monte Carlo Option Pricing

Monte Carlo simulation for European option pricing using Python, with a focus on numerical estimation, statistical analysis, and convergence behavior.

## Objectives

- Implement Monte Carlo pricing of a European call option using Geometric Brownian Motion (GBM).
- Compare Monte Carlo estimates with the analytical Black–Scholes price.
- Investigate how the number of simulation paths affects estimation accuracy and variability.
- Explore the convergence behavior of Monte Carlo estimators.

## Methodology

- Geometric Brownian Motion (GBM)
- Risk-neutral pricing
- Monte Carlo simulation
- Black–Scholes analytical benchmark
- Statistical analysis of repeated simulations

## Numerical Experiments

- Simulation path counts: 1,000, 10,000, and 100,000
- Repeated simulations to examine estimation variability
- Metrics: Mean, Standard Deviation, Standard Error of the Mean, and Mean Absolute Error (MAE)
- Convergence analysis based on the theoretical relationship `O(N^{-1/2})`

## Project Status

Implemented Monte Carlo simulation for European call option pricing and conducted numerical experiments to analyze estimation variability and convergence behavior.

## Tools

- Python
- NumPy
- Matplotlib
- Google Colab

## Disclaimer

This project is developed for educational and research preparation purposes. It is not intended for investment advice.
