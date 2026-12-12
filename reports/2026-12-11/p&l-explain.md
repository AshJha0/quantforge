# P&L explain: 2026-12-11

Result: **PASS** (4 checks, 0 failed, 0 warnings). Generated 2026-12-12T07:33Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.

Real moves of a proxy curve; synthetic product terms. USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. Years [2026], 21 day pairs, implementation rust. Threshold: spec `06-risk/pnl-explain.md`.

## Explained share by product

| Product | Days | Explained | Errors | Share | p50 rel | p95 rel | p99 rel | Spearman (reported) | KS D (reported) |
|---|---|---|---|---|---|---|---|---|---|
| OIS 2Y RECEIVE | 21 | 21 | 0 | 100.0% | 3.90e-04 | 1.70e-03 | 1.80e-03 | 0.9847 | 0.1429 |
| OIS 10Y RECEIVE | 21 | 21 | 0 | 100.0% | 1.31e-03 | 6.42e-03 | 6.65e-03 | 0.9987 | 0.0952 |
| OIS 30Y PAY | 21 | 21 | 0 | 100.0% | 1.55e-03 | 1.08e-02 | 1.24e-02 | 0.9948 | 0.0952 |
| Bond 4.25% 2035 | 21 | 21 | 0 | 100.0% | 1.09e-03 | 5.92e-03 | 6.17e-03 | 1.0000 | 0.0476 |


## Worst days

| Product | Start | End | Unexplained | Full P&L | Largest move (bp) |
|---|---|---|---|---|---|
| OIS 2Y RECEIVE | 2026-11-19 | 2026-11-20 | 110.94 | 61672.80 | 16.0 |
| OIS 2Y RECEIVE | 2026-11-10 | 2026-11-12 | 104.39 | -61435.21 | 16.0 |
| OIS 2Y RECEIVE | 2026-11-30 | 2026-12-01 | 57.81 | -47376.53 | 13.0 |
| OIS 2Y RECEIVE | 2026-11-25 | 2026-11-27 | 38.67 | -37861.61 | 9.0 |
| OIS 2Y RECEIVE | 2026-12-03 | 2026-12-04 | 28.96 | 33090.99 | 8.0 |
| OIS 10Y RECEIVE | 2026-11-30 | 2026-12-01 | 636.09 | -101585.05 | 13.0 |
| OIS 10Y RECEIVE | 2026-11-19 | 2026-11-20 | 628.22 | 94508.24 | 16.0 |
| OIS 10Y RECEIVE | 2026-11-10 | 2026-11-12 | 600.21 | -93539.73 | 16.0 |
| OIS 10Y RECEIVE | 2026-11-25 | 2026-11-27 | 299.02 | -70729.07 | 9.0 |
| OIS 10Y RECEIVE | 2026-12-08 | 2026-12-09 | 276.84 | 70752.83 | 9.0 |
| OIS 30Y PAY | 2026-11-30 | 2026-12-01 | -917.73 | 74110.72 | 13.0 |
| OIS 30Y PAY | 2026-11-19 | 2026-11-20 | -731.28 | -67561.21 | 16.0 |
| OIS 30Y PAY | 2026-11-25 | 2026-11-27 | -660.06 | 67391.86 | 9.0 |
| OIS 30Y PAY | 2026-11-10 | 2026-11-12 | -612.73 | 59120.70 | 16.0 |
| OIS 30Y PAY | 2026-12-08 | 2026-12-09 | -428.96 | -52520.25 | 9.0 |
| Bond 4.25% 2035 | 2026-11-19 | 2026-11-20 | 527.64 | 85475.34 | 16.0 |
| Bond 4.25% 2035 | 2026-11-10 | 2026-11-12 | 490.30 | -82881.51 | 16.0 |
| Bond 4.25% 2035 | 2026-11-30 | 2026-12-01 | 487.47 | -87687.19 | 13.0 |
| Bond 4.25% 2035 | 2026-11-25 | 2026-11-27 | 218.24 | -58940.45 | 9.0 |
| Bond 4.25% 2035 | 2026-12-08 | 2026-12-09 | 195.05 | 58472.03 | 9.0 |


## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| OIS 2Y RECEIVE explained share >= 95% | fail | ok | 100.0% of 21 days, 0 errors |
| OIS 10Y RECEIVE explained share >= 95% | fail | ok | 100.0% of 21 days, 0 errors |
| OIS 30Y PAY explained share >= 95% | fail | ok | 100.0% of 21 days, 0 errors |
| Bond 4.25% 2035 explained share >= 95% | fail | ok | 100.0% of 21 days, 0 errors |

## Data notices

- Source: US Department of the Treasury.
