# EOD curves: 2026-12-09

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-10T05:36Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-09, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-13 | 0.096 | 0.99583586 | 4.3517 | 4.3517 |
| 2027-02-16 | 0.189 | 0.99172374 | 4.3962 | 4.4421 |
| 2027-03-15 | 0.263 | 0.98844818 | 4.4177 | 4.4724 |
| 2027-04-14 | 0.345 | 0.98455062 | 4.5103 | 4.8069 |
| 2027-06-15 | 0.515 | 0.97683365 | 4.5506 | 4.6325 |
| 2027-12-15 | 1.016 | 0.95380060 | 4.6536 | 4.7593 |
| 2028-12-13 | 2.014 | 0.90908282 | 4.7335 | 4.8150 |
| 2029-12-13 | 3.014 | 0.86812884 | 4.6924 | 4.6096 |
| 2031-12-15 | 5.019 | 0.78847918 | 4.7348 | 4.7986 |
| 2033-12-14 | 7.019 | 0.71397632 | 4.7998 | 4.9628 |
| 2036-12-15 | 10.025 | 0.61251097 | 4.8898 | 5.1001 |
| 2046-12-13 | 20.025 | 0.33622478 | 5.4432 | 5.9979 |
| 2056-12-13 | 30.033 | 0.20262438 | 5.3155 | 5.0601 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.46 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.05 |
| 6M | 1.17 |
| 1Y | -991.65 |
| 2Y | -28,560.25 |
| 3Y | 6,346.12 |
| 5Y | -11,167.70 |
| 7Y | 45,744.76 |
| 10Y | 62,704.35 |
| 20Y | 62,744.61 |
| 30Y | -57,279.69 |
| Parallel | 79,532.19 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-08, from the latest yield curve data zip, with SONIA fixings to 2026-12-07. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 10Y 0.0009 |
| USD par quotes day change (warn) | warn | ok | largest 10Y 0.0009 |
| SOFR level | fail | ok | 2026-12-08: 0.0391 |
| SOFR day change | fail | ok | 0 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.202624, max 0.995836 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0435167, max 0.0544317 |
| USD curve forwards in band | fail | ok | min 0.0435167, max 0.0599787 |
| USD fixing vs shortest quote | warn | ok | -0.0039 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,532.20 vs DV01 79,532.19 |
| SONIA level | fail | ok | 2026-12-07: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 6 days, nominal 6 days |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-08, SONIA 2026-12-07 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
