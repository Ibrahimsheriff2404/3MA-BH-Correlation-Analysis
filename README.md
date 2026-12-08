# 3MA vs B-H Correlation Analysis (Electrical Steel)

## Question
Can the surface-based 3MA micromagnetic method predict the magnetic quantities
(Br, Hc, Hmax, Ps) that normally need a laboratory single-strip tester? Which
3MA parameters track them, and do they hold across loading conditions?

## Data
Non-oriented electrical steel, 21 specimen states: cyclic fatigue at 350, 320
and 200 MPa, plus monotonic tensile loading. 25 active 3MA parameters from
three channels (Harmonic Analysis, Barkhausen Noise, Incremental Permeability)
and 4 B-H quantities.
Values in this repository are min-max scaled to 0-1 per column. Pearson
correlations are unchanged by this scaling; the original values are not published.

## Method
1. Pearson correlation for every parameter-quantity pair, per loading condition
   (25 × 4 × 4 = 400 correlations).
2. STAR filter: a parameter is selected if |r| ≥ 0.70 under tensile loading
   and in at least two of the three cyclic groups.

## Results
![Heatmaps](images/heatmaps_all_conditions.png)

![STAR parameters](images/star_parameters.png)

- The pipeline reproduces the six STAR parameter-quantity pairs of the
  original thesis analysis.
- STAR pairs: µmax and A1 vs Br; Mr, Mmax and Mmean vs Hc; µmax vs Hmax.
  No parameter qualifies for Ps.
- Harmonic parameters dominate under tensile and 350 MPa loading but weaken at
  200 MPa. Incremental-permeability widths such as ΔH75µ correlate almost
  perfectly with Ps at 350 MPa (r = −0.994) but not under tensile loading
  (r = +0.051).

![Worked example](images/worked_example_DH75mu.png)

## Limitations
- Each correlation uses only 4-6 points (one mean per specimen state), so
  strong coefficients can occur by chance; no p-values are reported.
- Correlation does not imply causation.
- The sign of µmax vs Br flips at 200 MPa; the cause is an open question.

## How to run
```
pip install -r requirements.txt
jupyter lab
```
Open `correlation_analysis.ipynb` and run all cells.

## Tools
Python, pandas, NumPy, SciPy, Matplotlib, Seaborn, Jupyter
