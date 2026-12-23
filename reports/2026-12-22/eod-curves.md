# EOD curves: 2026-12-22

Result: **PASS** (39 checks, 0 failed, 1 warnings). Generated 2026-12-23T20:30Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-22, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-27 | 0.099 | 0.99567772 | 4.3918 | 4.3918 |
| 2027-02-26 | 0.181 | 0.99190451 | 4.4953 | 4.6194 |
| 2027-03-29 | 0.266 | 0.98815575 | 4.4835 | 4.4583 |
| 2027-04-28 | 0.348 | 0.98419141 | 4.5797 | 4.8909 |
| 2027-06-28 | 0.515 | 0.97627968 | 4.6608 | 4.8296 |
| 2027-12-29 | 1.019 | 0.95330965 | 4.6916 | 4.7230 |
| 2028-12-28 | 2.019 | 0.90759788 | 4.8017 | 4.9138 |
| 2029-12-27 | 3.016 | 0.86517357 | 4.8012 | 4.8003 |
| 2031-12-29 | 5.022 | 0.78535589 | 4.8113 | 4.8264 |
| 2033-12-29 | 7.025 | 0.70995049 | 4.8765 | 5.0402 |
| 2036-12-29 | 10.027 | 0.60627978 | 4.9905 | 5.2570 |
| 2046-12-27 | 20.027 | 0.33027952 | 5.5315 | 6.0740 |
| 2056-12-28 | 30.038 | 0.19625491 | 5.4209 | 5.1996 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.38 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.06 |
| 6M | 1.16 |
| 1Y | -993.31 |
| 2Y | -28,605.81 |
| 3Y | 6,339.43 |
| 5Y | -11,136.24 |
| 7Y | 45,651.17 |
| 10Y | 62,461.43 |
| 20Y | 62,270.50 |
| 30Y | -56,661.73 |
| Parallel | 79,317.16 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-17, from the latest yield curve data zip, with SONIA fixings to 2026-12-21. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 1M 0.0003 |
| USD par quotes day change (warn) | warn | ok | largest 1M 0.0003 |
| SOFR level | fail | ok | 2026-12-22: 0.0417 |
| SOFR day change | fail | ok | 0 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.196255, max 0.995678 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0439181, max 0.055315 |
| USD curve forwards in band | fail | ok | min 0.0439181, max 0.0607402 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,317.17 vs DV01 79,317.16 |
| SONIA level | fail | ok | 2026-12-21: value withheld |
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
| GBP BoE curve date vs SONIA | warn | NOT OK | BoE 2026-12-17, SONIA 2026-12-21 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
