# EOD curves: 2026-12-14

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-15T11:56Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-14, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-21 | 0.104 | 0.99549101 | 4.3408 | 4.3408 |
| 2027-02-18 | 0.181 | 0.99201204 | 4.4353 | 4.5636 |
| 2027-03-18 | 0.258 | 0.98867060 | 4.4243 | 4.3983 |
| 2027-04-20 | 0.348 | 0.98434247 | 4.5356 | 4.8527 |
| 2027-06-21 | 0.518 | 0.97650758 | 4.5910 | 4.7046 |
| 2027-12-20 | 1.016 | 0.95388863 | 4.6445 | 4.7000 |
| 2028-12-20 | 2.019 | 0.90994037 | 4.6740 | 4.7039 |
| 2029-12-19 | 3.016 | 0.86902629 | 4.6539 | 4.6132 |
| 2031-12-18 | 5.014 | 0.79186517 | 4.6545 | 4.6555 |
| 2033-12-20 | 7.022 | 0.71786826 | 4.7205 | 4.8852 |
| 2036-12-18 | 10.019 | 0.61612199 | 4.8338 | 5.0994 |
| 2046-12-19 | 20.027 | 0.34106267 | 5.3711 | 5.9089 |
| 2056-12-20 | 30.038 | 0.20685919 | 5.2457 | 4.9948 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.52 |
| 2M | -0.00 |
| 3M | 0.01 |
| 4M | -0.15 |
| 6M | 2.41 |
| 1Y | -988.75 |
| 2Y | -28,650.94 |
| 3Y | 6,352.83 |
| 5Y | -11,183.77 |
| 7Y | 45,817.29 |
| 10Y | 62,878.78 |
| 20Y | 63,125.21 |
| 30Y | -57,744.19 |
| Parallel | 79,599.20 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-14, from the latest yield curve data zip, with SONIA fixings to 2026-12-11. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 7Y 0.0004 |
| USD par quotes day change (warn) | warn | ok | largest 7Y 0.0004 |
| SOFR level | fail | ok | 2026-12-11: 0.0413 |
| SOFR day change | fail | ok | 0.0002 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0002 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.206859, max 0.995491 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.043408, max 0.0537109 |
| USD curve forwards in band | fail | ok | min 0.043408, max 0.0590893 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,599.21 vs DV01 79,599.20 |
| SONIA level | fail | ok | 2026-12-11: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 10 days, nominal 10 days |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-14, SONIA 2026-12-11 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
