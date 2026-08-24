# Quantitative Derivatives Pricing & Monte Carlo Volatility Engine

## Overview
A high-performance quantitative finance framework built in Python to price European and exotic financial derivatives, calculate risk parameters (Greeks), generate stochastic asset price paths using Geometric Brownian Motion (GBM), and map implied volatility surfaces.

## Key Highlights
* **Black-Scholes Analytical Pricing:** Coded explicit continuous-time PDE solutions for European Call and Put options and calculated closed-form Greeks ($\Delta, \gamma, \nu, \theta$).
* **Monte Carlo Stochastic Engine:** Simulates 100,000+ stochastic price trajectories via Geometric Brownian Motion for path-dependent option valuation and VaR estimation.
* **Implied Volatility Surface Extractor:** Uses SciPy root-finding optimization (Newton-Raphson) to extract Implied Volatility from option market prices and plot volatility skew/smiles.

## Tech Stack & Tools
* **Language:** Python
* **Libraries:** NumPy, SciPy, Pandas, Matplotlib
* **Financial Concepts:** Black-Scholes PDE, Monte Carlo Simulations, Geometric Brownian Motion (GBM), Implied Volatility (IV), Value-at-Risk (VaR)
