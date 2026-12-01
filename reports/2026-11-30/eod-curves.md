# EOD curves: 2026-11-30

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-01T05:39Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-11-30, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-06 | 0.101 | 0.99561934 | 4.3310 | 4.3310 |
| 2027-02-04 | 0.181 | 0.99215806 | 4.3539 | 4.3832 |
| 2027-03-04 | 0.258 | 0.98884432 | 4.3561 | 4.3611 |
| 2027-04-06 | 0.348 | 0.98469021 | 4.4341 | 4.6563 |
| 2027-06-04 | 0.510 | 0.97727355 | 4.5112 | 4.6772 |
| 2027-12-06 | 1.016 | 0.95435282 | 4.5966 | 4.6825 |
| 2028-12-06 | 2.019 | 0.90955334 | 4.6951 | 4.7948 |
| 2029-12-05 | 3.016 | 0.86795995 | 4.6946 | 4.6937 |
| 2031-12-04 | 5.014 | 0.78945955 | 4.7152 | 4.7464 |
| 2033-12-06 | 7.022 | 0.71429809 | 4.7915 | 4.9819 |
| 2036-12-04 | 10.019 | 0.61179943 | 4.9041 | 5.1679 |
| 2046-12-05 | 20.027 | 0.33623411 | 5.4423 | 5.9811 |
| 2056-12-06 | 30.038 | 0.20260083 | 5.3149 | 5.0602 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.46 |
| 2M | -0.00 |
| 3M | 0.01 |
| 4M | -0.06 |
| 6M | 2.24 |
| 1Y | -988.68 |
| 2Y | -28,651.08 |
| 3Y | 6,352.77 |
| 5Y | -11,166.16 |
| 7Y | 45,731.88 |
| 10Y | 62,733.44 |
| 20Y | 62,750.41 |
| 30Y | -57,281.42 |
| Parallel | 79,473.86 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (80 maturities) for 2026-11-27, from the latest yield curve data zip, with SONIA fixings to 2026-11-26. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 2Y 0.0005 |
| USD par quotes day change (warn) | warn | ok | largest 2Y 0.0005 |
| SOFR level | fail | ok | 2026-11-27: 0.0398 |
| SOFR day change | fail | ok | 0.0003 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0003 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.202601, max 0.995619 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0433095, max 0.0544228 |
| USD curve forwards in band | fail | ok | min 0.0433095, max 0.0598105 |
| USD fixing vs shortest quote | warn | ok | -0.003 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,473.87 vs DV01 79,473.86 |
| SONIA level | fail | ok | 2026-11-26: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 20 days, nominal 20 days |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-11-27, SONIA 2026-11-26 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
