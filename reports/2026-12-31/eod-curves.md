# EOD curves: 2026-12-31

Result: **PASS** (39 checks, 0 failed, 1 warnings). Generated 2026-12-31T21:17Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-31, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-02-09 | 0.110 | 0.99516528 | 4.4224 | 4.4224 |
| 2027-03-09 | 0.186 | 0.99173357 | 4.4556 | 4.5030 |
| 2027-04-07 | 0.266 | 0.98812561 | 4.4949 | 4.5873 |
| 2027-05-07 | 0.348 | 0.98416766 | 4.5866 | 4.8832 |
| 2027-07-08 | 0.518 | 0.97613354 | 4.6650 | 4.8256 |
| 2028-01-07 | 1.019 | 0.95257574 | 4.7671 | 4.8726 |
| 2029-01-09 | 2.027 | 0.90493666 | 4.9270 | 5.0886 |
| 2030-01-09 | 3.027 | 0.86093332 | 4.9461 | 4.9848 |
| 2032-01-07 | 5.022 | 0.77843742 | 4.9875 | 5.0503 |
| 2034-01-09 | 7.030 | 0.69994925 | 5.0745 | 5.2923 |
| 2037-01-07 | 10.027 | 0.59514193 | 5.1754 | 5.4119 |
| 2047-01-09 | 20.038 | 0.31865629 | 5.7073 | 6.2400 |
| 2057-01-09 | 30.047 | 0.18619188 | 5.5946 | 5.3689 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -23.09 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.03 |
| 6M | 1.10 |
| 1Y | -980.46 |
| 2Y | -28,473.60 |
| 3Y | 6,333.74 |
| 5Y | -11,063.96 |
| 7Y | 45,286.60 |
| 10Y | 62,026.01 |
| 20Y | 61,279.57 |
| 30Y | -55,475.95 |
| Parallel | 78,909.94 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-17, from the latest yield curve data zip, with SONIA fixings to 2026-12-29. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 5Y 0.0017 |
| USD par quotes day change (warn) | warn | ok | largest 5Y 0.0017 |
| SOFR level | fail | ok | 2026-12-30: 0.042 |
| SOFR day change | fail | ok | 0.0001 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0001 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.186192, max 0.995165 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0442238, max 0.0570727 |
| USD curve forwards in band | fail | ok | min 0.0442238, max 0.0624003 |
| USD fixing vs shortest quote | warn | ok | -0.0017 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 78,909.94 vs DV01 78,909.94 |
| SONIA level | fail | ok | 2026-12-29: value withheld |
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
| GBP BoE curve date vs SONIA | warn | NOT OK | BoE 2026-12-17, SONIA 2026-12-29 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
