## Monte-Carlo-Option-Pricing
Monte Carlo simulation for European option pricing using geometric Brownian motion, Black–Scholes benchmarking, convergence analysis and antithetic variance reduction.


**Project overview:** Estimates European call and put option prices via Monte Carlo simulation under geometric Brownian motion (GBM), comparing results to Black-Scholes across simulation sizes and volatility levels.

**Mathematical methodology:** Models terminal stock prices under a risk-neutral, zero-dividend GBM process using standard normal draws, discounts expected payoffs, and benchmarks against closed-form Black-Scholes formulas.

**Key results:** 
### Model Parameters

The simulation was conducted using the following hypothetical market parameters:

| Parameter | Symbol | Value |
|---|---|---:|
| Initial stock price | $S_0$ | 100 |
| Strike price | $K$ | 105 |
| Risk-free interest rate | $r$ | 5% |
| Annualised volatility | $\sigma$ | 20% |
| Time to maturity | $T$ | 1 year |
| Number of simulations | $N$ | 10,000 |

### Monte Carlo vs. Black-Scholes

| Metric | Call Option | Put Option |
|---|---:|---:|
| Black-Scholes Price | 8.021 | 7.900 |
| Monte Carlo Price | 7.940 | 7.999 |
| Standard Error | 0.132 | 0.105 |
| Pricing Difference | -0.082 | +0.098 |
| 95% Confidence Interval | [7.680, 8.199] | [7.793, 8.204] |

Both analytical Black-Scholes prices fall within their respective
95% confidence intervals, indicating that the observed pricing
differences are consistent with Monte Carlo sampling variability.

### Variance Reduction

Antithetic variates were implemented to improve estimation
precision while maintaining a fixed simulation budget.

| Metric | Call Option | Put Option |
|---|---:|---:|
| Standard Monte Carlo SE | 0.132 | 0.105 |
| Antithetic Monte Carlo SE | 0.105 | 0.067 |
| **Standard Error Reduction** | **20.7%** | **36.0%** |

The results demonstrate that antithetic variates can improve
estimation precision without increasing the number of simulated
terminal stock prices.

**Visualisations:** A path and terminal distribution section is introduced at the end, but the provided snippet cuts off before showing or confirming plotted outputs.

**Libraries and dependencies:** Uses numpy, matplotlib.pyplot, and scipy.stats.norm with a seeded generator.

**Instructions for running the notebook:** Execute the code cells sequentially in a Jupyter environment, though the final cell is truncated in the provided excerpt.

**Limitations and future improvements:** Assumes European exercise, constant rates and volatility, log-normal returns without jumps, no dividends, and frictionless trading; the notebook itself is cut off mid-code before completing path simulations, convergence checks, or volatility sensitivity runs.
