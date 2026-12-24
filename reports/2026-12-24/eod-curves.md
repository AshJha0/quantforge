# EOD curves: 2026-12-24

Result: **PASS** (39 checks, 0 failed, 1 warnings). Generated 2026-12-24T20:31Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-24, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-02-02 | 0.110 | 0.99518731 | 4.4022 | 4.4022 |
| 2027-03-02 | 0.186 | 0.99160134 | 4.5271 | 4.7057 |
| 2027-03-31 | 0.266 | 0.98813830 | 4.4901 | 4.4033 |
| 2027-05-03 | 0.356 | 0.98374713 | 4.6008 | 4.9262 |
| 2027-07-01 | 0.518 | 0.97613739 | 4.6643 | 4.8041 |
| 2027-12-31 | 1.019 | 0.95304408 | 4.7189 | 4.7754 |
| 2029-01-03 | 2.030 | 0.90715301 | 4.7999 | 4.8815 |
| 2030-01-03 | 3.030 | 0.86465089 | 4.7994 | 4.7985 |
| 2031-12-31 | 5.022 | 0.78539443 | 4.8103 | 4.8268 |
| 2034-01-03 | 7.033 | 0.70913728 | 4.8871 | 5.0790 |
| 2036-12-31 | 10.027 | 0.60497874 | 5.0119 | 5.3049 |
| 2047-01-03 | 20.041 | 0.32864698 | 5.5524 | 6.0937 |
| 2057-01-03 | 30.049 | 0.19494697 | 5.4411 | 5.2183 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -23.41 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.03 |
| 6M | 1.11 |
| 1Y | -981.64 |
| 2Y | -28,517.47 |
| 3Y | 6,341.87 |
| 5Y | -11,122.31 |
| 7Y | 45,554.69 |
| 10Y | 62,458.02 |
| 20Y | 62,132.24 |
| 30Y | -56,506.36 |
| Parallel | 79,336.70 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-17, from the latest yield curve data zip, with SONIA fixings to 2026-12-22. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 2M 0.0002 |
| USD par quotes day change (warn) | warn | ok | largest 2M 0.0002 |
| SOFR level | fail | ok | 2026-12-23: 0.0419 |
| SOFR day change | fail | ok | 0.0002 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0002 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.194947, max 0.995187 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0440218, max 0.0555245 |
| USD curve forwards in band | fail | ok | min 0.0440218, max 0.0609374 |
| USD fixing vs shortest quote | warn | ok | -0.0016 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,336.71 vs DV01 79,336.70 |
| SONIA level | fail | ok | 2026-12-22: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 13 days, nominal 13 days |
| GBP BoE OIS spot zero rates in band | fail | ok | value withheld; 50 maturities |
| GBP BoE OIS spot forwards in band | fail | ok | value withheld |
| GBP BoE OIS spot day change | fail | ok | value withheld vs 0.01 |
| GBP BoE OIS spot day change (warn) | warn | ok | value withheld vs 0.003 |
| GBP BoE nominal spot zero rates in band | fail | ok | value withheld; 79 maturities |
| GBP BoE nominal spot forwards in band | fail | ok | value withheld |
| GBP BoE nominal spot day change | fail | ok | value withheld vs 0.01 |
| GBP BoE nominal spot day change (warn) | warn | ok | value withheld vs 0.003 |
| GBP OIS vs nominal gap | warn | ok | value withheld vs 0.015; 49 shared maturities |
| GBP SONIA vs shortest OIS spot | warn | ok | value withheld vs 0.0075; OIS shortest maturity 0.5y |
| GBP BoE curve date vs SONIA | warn | NOT OK | BoE 2026-12-17, SONIA 2026-12-22 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
