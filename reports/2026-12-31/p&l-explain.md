# P&L explain: 2026-12-31

Result: **PASS** (4 checks, 0 failed, 0 warnings). Generated 2026-12-31T21:17Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.

Real moves of a proxy curve; synthetic product terms. USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. Years [2026], 34 day pairs, implementation rust. Threshold: spec `06-risk/pnl-explain.md`.

## Explained share by product

| Product | Days | Explained | Errors | Share | p50 rel | p95 rel | p99 rel | Spearman (reported) | KS D (reported) |
|---|---|---|---|---|---|---|---|---|---|
| OIS 2Y RECEIVE | 34 | 34 | 0 | 100.0% | 3.82e-04 | 1.70e-03 | 1.85e-03 | 0.9829 | 0.0882 |
| OIS 10Y RECEIVE | 34 | 34 | 0 | 100.0% | 1.31e-03 | 6.42e-03 | 7.89e-03 | 0.9972 | 0.1176 |
| OIS 30Y PAY | 34 | 34 | 0 | 100.0% | 1.55e-03 | 1.08e-02 | 1.42e-02 | 0.9960 | 0.0882 |
| Bond 4.25% 2035 | 34 | 34 | 0 | 100.0% | 1.09e-03 | 5.92e-03 | 7.15e-03 | 1.0000 | 0.0588 |


## Worst days

| Product | Start | End | Unexplained | Full P&L | Largest move (bp) |
|---|---|---|---|---|---|
| OIS 2Y RECEIVE | 2026-12-30 | 2026-12-31 | 130.95 | -70718.43 | 17.0 |
| OIS 2Y RECEIVE | 2026-11-19 | 2026-11-20 | 110.94 | 61672.80 | 16.0 |
| OIS 2Y RECEIVE | 2026-11-10 | 2026-11-12 | 104.39 | -61435.21 | 16.0 |
| OIS 2Y RECEIVE | 2026-11-30 | 2026-12-01 | 57.81 | -47376.53 | 13.0 |
| OIS 2Y RECEIVE | 2026-12-16 | 2026-12-17 | 54.95 | -47267.76 | 11.0 |
| OIS 10Y RECEIVE | 2026-12-30 | 2026-12-31 | 918.25 | -116313.97 | 17.0 |
| OIS 10Y RECEIVE | 2026-11-30 | 2026-12-01 | 636.09 | -101585.05 | 13.0 |
| OIS 10Y RECEIVE | 2026-11-19 | 2026-11-20 | 628.22 | 94508.24 | 16.0 |
| OIS 10Y RECEIVE | 2026-11-10 | 2026-11-12 | 600.21 | -93539.73 | 16.0 |
| OIS 10Y RECEIVE | 2026-12-16 | 2026-12-17 | 318.42 | -70555.96 | 11.0 |
| OIS 30Y PAY | 2026-12-30 | 2026-12-31 | -1236.96 | 87237.68 | 17.0 |
| OIS 30Y PAY | 2026-11-30 | 2026-12-01 | -917.73 | 74110.72 | 13.0 |
| OIS 30Y PAY | 2026-11-19 | 2026-11-20 | -731.28 | -67561.21 | 16.0 |
| OIS 30Y PAY | 2026-11-25 | 2026-11-27 | -660.06 | 67391.86 | 9.0 |
| OIS 30Y PAY | 2026-11-10 | 2026-11-12 | -612.73 | 59120.70 | 16.0 |
| Bond 4.25% 2035 | 2026-12-30 | 2026-12-31 | 742.61 | -103877.90 | 17.0 |
| Bond 4.25% 2035 | 2026-11-19 | 2026-11-20 | 527.64 | 85475.34 | 16.0 |
| Bond 4.25% 2035 | 2026-11-10 | 2026-11-12 | 490.30 | -82881.51 | 16.0 |
| Bond 4.25% 2035 | 2026-11-30 | 2026-12-01 | 487.47 | -87687.19 | 13.0 |
| Bond 4.25% 2035 | 2026-12-16 | 2026-12-17 | 245.12 | -60642.04 | 11.0 |


## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| OIS 2Y RECEIVE explained share >= 95% | fail | ok | 100.0% of 34 days, 0 errors |
| OIS 10Y RECEIVE explained share >= 95% | fail | ok | 100.0% of 34 days, 0 errors |
| OIS 30Y PAY explained share >= 95% | fail | ok | 100.0% of 34 days, 0 errors |
| Bond 4.25% 2035 explained share >= 95% | fail | ok | 100.0% of 34 days, 0 errors |

## Data notices

- Source: US Department of the Treasury.
