# EOD curves: 2026-12-21

Result: **PASS** (39 checks, 0 failed, 1 warnings). Generated 2026-12-22T20:45Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-21, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-27 | 0.101 | 0.99558876 | 4.3613 | 4.3613 |
| 2027-02-25 | 0.181 | 0.99190356 | 4.4958 | 4.6675 |
| 2027-03-25 | 0.258 | 0.98851977 | 4.4835 | 4.4546 |
| 2027-04-27 | 0.348 | 0.98421359 | 4.5732 | 4.8287 |
| 2027-06-25 | 0.510 | 0.97653899 | 4.6588 | 4.8429 |
| 2027-12-28 | 1.019 | 0.95311046 | 4.7121 | 4.7654 |
| 2028-12-28 | 2.022 | 0.90731214 | 4.8107 | 4.9110 |
| 2029-12-27 | 3.019 | 0.86481723 | 4.8105 | 4.8100 |
| 2031-12-26 | 5.016 | 0.78560009 | 4.8103 | 4.8101 |
| 2033-12-28 | 7.025 | 0.70941546 | 4.8873 | 5.0795 |
| 2036-12-26 | 10.022 | 0.60654902 | 4.9888 | 5.2266 |
| 2046-12-27 | 20.030 | 0.33029218 | 5.5306 | 6.0731 |
| 2056-12-28 | 30.041 | 0.19626166 | 5.4203 | 5.1996 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.38 |
| 2M | -0.00 |
| 3M | 0.01 |
| 4M | -0.07 |
| 6M | 2.80 |
| 1Y | -987.68 |
| 2Y | -28,633.15 |
| 3Y | 6,340.90 |
| 5Y | -11,125.08 |
| 7Y | 45,565.63 |
| 10Y | 62,472.24 |
| 20Y | 62,253.21 |
| 30Y | -56,657.29 |
| Parallel | 79,222.11 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-17, from the latest yield curve data zip, with SONIA fixings to 2026-12-18. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 2Y 0.0005 |
| USD par quotes day change (warn) | warn | ok | largest 2Y 0.0005 |
| SOFR level | fail | ok | 2026-12-21: 0.0417 |
| SOFR day change | fail | ok | 0.0001 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0001 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.196262, max 0.995589 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0436125, max 0.0553055 |
| USD curve forwards in band | fail | ok | min 0.0436125, max 0.0607309 |
| USD fixing vs shortest quote | warn | ok | -0.0014 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,222.12 vs DV01 79,222.11 |
| SONIA level | fail | ok | 2026-12-18: value withheld |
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
| GBP BoE curve date vs SONIA | warn | NOT OK | BoE 2026-12-17, SONIA 2026-12-18 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
