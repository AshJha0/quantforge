# SOFR check: 2026-12-17

Result: **PASS** (12 checks, 0 failed, 0 warnings). Generated 2026-12-17T19:38Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## Published averages against the library

NY Fed 30/90/180-day SOFR averages for the last 5 publications. Pass if |library - published| ≤ 1e-07 (published to 5 decimals in percent, so half a unit is 5e-8). Implementation: rust.
10 average(s) skipped: the window starts before the forward start 2026-11-10, inside an R3 holdout (research/preregs/DEVIATION-2026-11-12.md).
| Date | Window (d) | Published (%) | Library (%) | Diff (decimal) | Operation |
|---|---|---|---|---|---|
| 2026-12-11 | 30 | 3.94574 | 3.9457381 | -1.89e-08 | rates.ois.compound |
| 2026-12-14 | 30 | 3.96913 | 3.9691265 | -3.48e-08 | rates.ois.compound |
| 2026-12-15 | 30 | 3.97717 | 3.9771662 | -3.77e-08 | rates.ois.compound |
| 2026-12-16 | 30 | 3.98720 | 3.9871983 | -1.71e-08 | rates.ois.compound_dated |
| 2026-12-17 | 30 | 3.99556 | 3.9955584 | -1.60e-08 | rates.ois.compound_dated |


## SOFR Index

| From | To | Index-implied (%) | Library (%) | Diff |
|---|---|---|---|---|
| 2026-12-11 | 2026-12-14 | 4.13002 | 4.13000 | -2.3e-07 |
| 2026-12-14 | 2026-12-15 | 4.14002 | 4.14000 | -2.4e-07 |
| 2026-12-15 | 2026-12-16 | 4.20014 | 4.20000 | -1.4e-06 |
| 2026-12-16 | 2026-12-17 | 4.17984 | 4.18000 | 1.6e-06 |


## USD-LIBOR-3M fallback

Skipped: a 3M period ending 2026-12-16 starts before the forward start 2026-11-10 (R6-19).

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| SOFR level | fail | ok | 2026-12-16: 0.0418 |
| SOFR day change | fail | ok | 0.0002 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0002 vs 0.0025 |
| 30-day average 2026-12-11 | fail | ok | diff -1.89e-08 |
| 30-day average 2026-12-14 | fail | ok | diff -3.48e-08 |
| 30-day average 2026-12-15 | fail | ok | diff -3.77e-08 |
| 30-day average 2026-12-16 | fail | ok | diff -1.71e-08 |
| 30-day average 2026-12-17 | fail | ok | diff -1.60e-08 |
| Index step 2026-12-14 | warn | ok | diff -2.28e-07 |
| Index step 2026-12-15 | warn | ok | diff -2.40e-07 |
| Index step 2026-12-16 | warn | ok | diff -1.45e-06 |
| Index step 2026-12-17 | warn | ok | diff 1.64e-06 |

## Data notices

- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
