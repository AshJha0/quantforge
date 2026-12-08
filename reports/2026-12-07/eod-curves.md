# EOD curves: 2026-12-07

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-08T04:10Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-07, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-13 | 0.101 | 0.99561934 | 4.3310 | 4.3310 |
| 2027-02-11 | 0.181 | 0.99206698 | 4.4047 | 4.4988 |
| 2027-03-11 | 0.258 | 0.98871962 | 4.4050 | 4.4058 |
| 2027-04-13 | 0.348 | 0.98448471 | 4.4941 | 4.7477 |
| 2027-06-11 | 0.510 | 0.97708073 | 4.5499 | 4.6702 |
| 2027-12-13 | 1.016 | 0.95397931 | 4.6351 | 4.7208 |
| 2028-12-13 | 2.019 | 0.90866304 | 4.7436 | 4.8535 |
| 2029-12-12 | 3.016 | 0.86695865 | 4.7329 | 4.7112 |
| 2031-12-11 | 5.014 | 0.78629362 | 4.7954 | 4.8897 |
| 2033-12-13 | 7.022 | 0.71032520 | 4.8709 | 5.0596 |
| 2036-12-11 | 10.019 | 0.60697046 | 4.9832 | 5.2462 |
| 2046-12-12 | 20.027 | 0.33265203 | 5.4958 | 6.0089 |
| 2056-12-13 | 30.038 | 0.19931396 | 5.3694 | 5.1165 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.41 |
| 2M | -0.00 |
| 3M | 0.01 |
| 4M | -0.06 |
| 6M | 2.23 |
| 1Y | -987.65 |
| 2Y | -28,630.42 |
| 3Y | 6,350.13 |
| 5Y | -11,141.87 |
| 7Y | 45,620.87 |
| 10Y | 62,515.50 |
| 20Y | 62,420.11 |
| 30Y | -56,868.52 |
| Parallel | 79,270.91 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (80 maturities) for 2026-12-04, from the latest yield curve data zip, with SONIA fixings to 2026-12-03. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 3M 0.0003 |
| USD par quotes day change (warn) | warn | ok | largest 3M 0.0003 |
| SOFR level | fail | ok | 2026-12-04: 0.0391 |
| SOFR day change | fail | ok | 0.0002 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0002 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.199314, max 0.995619 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0433095, max 0.0549576 |
| USD curve forwards in band | fail | ok | min 0.0433095, max 0.0600889 |
| USD fixing vs shortest quote | warn | ok | -0.0037 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,270.92 vs DV01 79,270.91 |
| SONIA level | fail | ok | 2026-12-03: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 4 days, nominal 4 days |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-04, SONIA 2026-12-03 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
