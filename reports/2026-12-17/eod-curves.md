# EOD curves: 2026-12-17

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-18T19:37Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-17, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-25 | 0.107 | 0.99535032 | 4.3618 | 4.3618 |
| 2027-02-24 | 0.189 | 0.99156371 | 4.4816 | 4.6374 |
| 2027-03-24 | 0.266 | 0.98829432 | 4.4307 | 4.3052 |
| 2027-04-23 | 0.348 | 0.98429851 | 4.5484 | 4.9291 |
| 2027-06-23 | 0.515 | 0.97655296 | 4.6064 | 4.7272 |
| 2027-12-23 | 1.016 | 0.95353303 | 4.6812 | 4.7579 |
| 2028-12-26 | 2.027 | 0.90797426 | 4.7617 | 4.8427 |
| 2029-12-26 | 3.027 | 0.86576292 | 4.7613 | 4.7605 |
| 2031-12-24 | 5.022 | 0.78691515 | 4.7718 | 4.7877 |
| 2033-12-23 | 7.022 | 0.71145108 | 4.8484 | 5.0407 |
| 2036-12-24 | 10.027 | 0.60804212 | 4.9615 | 5.2259 |
| 2046-12-26 | 20.038 | 0.33204927 | 5.5018 | 6.0430 |
| 2056-12-26 | 30.047 | 0.19790409 | 5.3915 | 5.1708 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -18.81 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.03 |
| 6M | 1.11 |
| 1Y | -982.58 |
| 2Y | -28,535.64 |
| 3Y | 6,331.89 |
| 5Y | -11,148.29 |
| 7Y | 45,628.82 |
| 10Y | 62,586.01 |
| 20Y | 62,381.00 |
| 30Y | -56,836.50 |
| Parallel | 79,406.97 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-17, from the latest yield curve data zip, with SONIA fixings to 2026-12-16. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 3Y 0.0011 |
| USD par quotes day change (warn) | warn | ok | largest 3Y 0.0011 |
| SOFR level | fail | ok | 2026-12-17: 0.0417 |
| SOFR day change | fail | ok | 0.0001 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0001 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.197904, max 0.99535 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0436177, max 0.0550181 |
| USD curve forwards in band | fail | ok | min 0.0430525, max 0.0604299 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,406.97 vs DV01 79,406.97 |
| SONIA level | fail | ok | 2026-12-16: value withheld |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-17, SONIA 2026-12-16 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
