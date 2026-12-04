# EOD curves: 2026-12-03

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-04T22:25Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-03, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-11 | 0.107 | 0.99537181 | 4.3416 | 4.3416 |
| 2027-02-10 | 0.189 | 0.99173060 | 4.3926 | 4.4589 |
| 2027-03-10 | 0.266 | 0.98844355 | 4.3739 | 4.3278 |
| 2027-04-09 | 0.348 | 0.98453469 | 4.4795 | 4.8209 |
| 2027-06-09 | 0.515 | 0.97694648 | 4.5282 | 4.6297 |
| 2027-12-09 | 1.016 | 0.95371750 | 4.6621 | 4.7997 |
| 2028-12-11 | 2.025 | 0.90717572 | 4.8116 | 4.9623 |
| 2029-12-11 | 3.025 | 0.86378912 | 4.8411 | 4.9008 |
| 2031-12-10 | 5.022 | 0.78299346 | 4.8713 | 4.9170 |
| 2033-12-09 | 7.022 | 0.70653170 | 4.9472 | 5.1378 |
| 2036-12-10 | 10.027 | 0.60277222 | 5.0483 | 5.2846 |
| 2046-12-11 | 20.036 | 0.32888627 | 5.5503 | 6.0533 |
| 2056-12-11 | 30.044 | 0.19708218 | 5.4059 | 5.1167 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -18.71 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.03 |
| 6M | 1.11 |
| 1Y | -982.79 |
| 2Y | -28,524.79 |
| 3Y | 6,330.08 |
| 5Y | -11,117.53 |
| 7Y | 45,487.89 |
| 10Y | 62,310.86 |
| 20Y | 62,035.51 |
| 30Y | -56,467.20 |
| Parallel | 79,054.40 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (80 maturities) for 2026-12-03, from the latest yield curve data zip, with SONIA fixings to 2026-12-02. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 2M 0.0005 |
| USD par quotes day change (warn) | warn | ok | largest 2M 0.0005 |
| SOFR level | fail | ok | 2026-12-03: 0.0393 |
| SOFR day change | fail | ok | 0.0006 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0006 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.197082, max 0.995372 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0434157, max 0.0555033 |
| USD curve forwards in band | fail | ok | min 0.0432781, max 0.060533 |
| USD fixing vs shortest quote | warn | ok | -0.0036 vs ±0.0075 |
| USD par probe 10Y | fail | ok | ok |
| USD par probe 15Y | fail | ok | ok |
| USD par probe 1Y | fail | ok | ok |
| USD par probe 20Y | fail | ok | ok |
| USD par probe 2Y | fail | ok | ok |
| USD par probe 30Y | fail | ok | ok |
| USD par probe 3Y | fail | ok | ok |
| USD par probe 5Y | fail | ok | ok |
| USD par probe 7Y | fail | ok | ok |
| USD key-rate risk | fail | ok | 50/50 trades ok; failed none |
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,054.41 vs DV01 79,054.40 |
| SONIA level | fail | ok | 2026-12-02: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 3 days, nominal 3 days |
| GBP BoE OIS spot zero rates in band | fail | ok | value withheld; 50 maturities |
| GBP BoE OIS spot forwards in band | fail | ok | value withheld |
| GBP BoE OIS spot day change | fail | ok | value withheld vs 0.01 |
| GBP BoE OIS spot day change (warn) | warn | ok | value withheld vs 0.003 |
| GBP BoE nominal spot zero rates in band | fail | ok | value withheld; 80 maturities |
| GBP BoE nominal spot forwards in band | fail | ok | value withheld |
| GBP BoE nominal spot day change | fail | ok | value withheld vs 0.01 |
| GBP BoE nominal spot day change (warn) | warn | ok | value withheld vs 0.003 |
| GBP OIS vs nominal gap | warn | ok | value withheld vs 0.015; 50 shared maturities |
| GBP SONIA vs shortest OIS spot | warn | ok | value withheld vs 0.0075; OIS shortest maturity 0.5y |
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-03, SONIA 2026-12-02 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
