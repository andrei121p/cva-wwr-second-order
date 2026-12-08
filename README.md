# Second-order wrong-way risk corrections to CVA

Code and results for the preprint

> A.-E. Pătularu, *Second-order wrong-way risk corrections to CVA under Heston and Gaussian short-rate dynamics*, 2026.

The paper approximates the credit valuation adjustment (CVA) of a claim whose counterparty has a Cox–Ingersoll–Ross default intensity correlated with the market. It uses a second-order expansion in the correlation, with coefficients computed under the survival forward measure. The repository contains the implementations for four exposure models and their Monte Carlo benchmarks. It also contains the results of all 216 test cases and the scripts that produce every table and figure of the paper from these results.

| Model | Claim | Notebook |
|---|---|---|
| Black–Scholes / CIR | European call | `notebooks/black_scholes_heston.ipynb`, cell 1 |
| Heston / CIR | European call | `notebooks/black_scholes_heston.ipynb`, cell 2 |
| Hull–White / CIR | zero-coupon bond | `notebooks/hull_white_g2pp.ipynb`, cell 3 |
| G2++ / CIR | zero-coupon bond | `notebooks/hull_white_g2pp.ipynb`, cells 4–7 |

## Repository layout

```
notebooks/
  black_scholes_heston.ipynb   approximation and Monte Carlo benchmark, Black–Scholes and Heston
  hull_white_g2pp.ipynb        approximation and Monte Carlo benchmark, Hull–White and G2++
analysis/
  data/                        results of the 216 test cases and auxiliary results
  error_sources.py             exponential form of the bond expansion and odd-part error fit (Section 5.4)
  make_tables.py               writes every table of the paper and the numbers quoted in Section 5
figures/
  cva-curves.py                draws Figures 1-3
  style/, DESIGN.md            figure style (fonts, sizes)
  data/cva_results.csv         copy of analysis/data/tables_with_cva0.csv
```

The cell numbers above count code cells from 1. In `hull_white_g2pp.ipynb`, cell 2 is an earlier variant of the Hull–White approximation that the paper does not use. Its mean-reversion integral uses 1 − γ²B instead of 1 + (γ²/α)B, so its values differ from the paper. The tables of the paper come from cell 3.

## Data

`analysis/data/tables_with_cva0.csv` has one row per test case, with these columns:

| Column | Meaning |
|---|---|
| `model` | `BS`, `Heston`, `HW` or `G2++` |
| `iset` | intensity set `I`–`IV` of Table 1 |
| `T` | maturity |
| `rho` | correlation (for G2++, ρ_xλ = ρ and ρ_yλ = 0.4ρ) |
| `cva2` | second-order approximation |
| `cvamc` | Monte Carlo benchmark (10^7 paths, Δt = 10^-3) |
| `ci` | 95% half-width of the benchmark |
| `cva0` | CVA under independence (exact) |

CVA values are per notional 100 for the call and per notional 1 for the bond.

The other files in `analysis/data` hold auxiliary results:

- `bs_moment_decomposition.csv` and `bs_moments.json` hold the Black–Scholes approximation with Monte Carlo moments (Table 3).
- `check_estimates.csv` holds the independent Monte Carlo estimates (Table 5).

## Reproducing the tables and figures

```bash
python -m pip install -r requirements.txt
python analysis/make_tables.py     # writes tables/*.tex and tables/numbers.tex
python figures/cva-curves.py       # writes figures/outputs/cva-{equity,rates,errors}.{pdf,png}
```

Both scripts read only the result files and run in a few seconds.

## Re-running the benchmarks

The notebooks recompute the approximations, which take about a second per case, and the Monte Carlo benchmarks. Each benchmark value uses 10^7 paths and was run on a GPU with CuPy. Without CuPy the notebooks fall back to NumPy on the CPU, which is much slower, and the number of paths can be lowered at the top of each cell.

## Citation

If you use this code, please cite the paper (see `CITATION.cff`).

## License

MIT, see `LICENSE`.
