# SOFR check: 2026-12-30

Result: **PASS** (12 checks, 0 failed, 0 warnings). Generated 2026-12-30T21:09Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## Published averages against the library

NY Fed 30/90/180-day SOFR averages for the last 5 publications. Pass if |library - published| ≤ 1e-07 (published to 5 decimals in percent, so half a unit is 5e-8). Implementation: rust.
10 average(s) skipped: the window starts before the forward start 2026-11-10, inside an R3 holdout (research/preregs/DEVIATION-2026-11-12.md).
| Date | Window (d) | Published (%) | Library (%) | Diff (decimal) | Operation |
|---|---|---|---|---|---|
| 2026-12-23 | 30 | 4.04772 | 4.0477209 | 9.42e-09 | rates.ois.compound_dated |
| 2026-12-24 | 30 | 4.05675 | 4.0567503 | 3.17e-09 | rates.ois.compound_dated |
| 2026-12-28 | 30 | 4.09214 | 4.0921443 | 4.28e-08 | rates.ois.compound |
| 2026-12-29 | 30 | 4.10019 | 4.1001854 | -4.61e-08 | rates.ois.compound |
| 2026-12-30 | 30 | 4.10788 | 4.1078774 | -2.60e-08 | rates.ois.compound_dated |


## SOFR Index

| From | To | Index-implied (%) | Library (%) | Diff |
|---|---|---|---|---|
| 2026-12-23 | 2026-12-24 | 4.19002 | 4.19000 | -2.3e-07 |
| 2026-12-24 | 2026-12-28 | 4.22001 | 4.22000 | -1.4e-07 |
| 2026-12-28 | 2026-12-29 | 4.22009 | 4.22000 | -8.6e-07 |
| 2026-12-29 | 2026-12-30 | 4.20998 | 4.21000 | 2.0e-07 |


## USD-LIBOR-3M fallback

Skipped: a 3M period ending 2026-12-29 starts before the forward start 2026-11-10 (R6-19).

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| SOFR level | fail | ok | 2026-12-29: 0.0421 |
| SOFR day change | fail | ok | 0.0001 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0001 vs 0.0025 |
| 30-day average 2026-12-23 | fail | ok | diff 9.42e-09 |
| 30-day average 2026-12-24 | fail | ok | diff 3.17e-09 |
| 30-day average 2026-12-28 | fail | ok | diff 4.28e-08 |
| 30-day average 2026-12-29 | fail | ok | diff -4.61e-08 |
| 30-day average 2026-12-30 | fail | ok | diff -2.60e-08 |
| Index step 2026-12-24 | warn | ok | diff -2.28e-07 |
| Index step 2026-12-28 | warn | ok | diff -1.40e-07 |
| Index step 2026-12-29 | warn | ok | diff -8.61e-07 |
| Index step 2026-12-30 | warn | ok | diff 2.04e-07 |

## Data notices

- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
