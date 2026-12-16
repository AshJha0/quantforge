# EOD curves: 2026-12-15

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-16T07:20Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-15, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-21 | 0.101 | 0.99559896 | 4.3512 | 4.3512 |
| 2027-02-19 | 0.181 | 0.99201266 | 4.4350 | 4.5419 |
| 2027-03-19 | 0.258 | 0.98866995 | 4.4245 | 4.4000 |
| 2027-04-21 | 0.348 | 0.98439777 | 4.5195 | 4.7898 |
| 2027-06-22 | 0.518 | 0.97650217 | 4.5921 | 4.7409 |
| 2027-12-21 | 1.016 | 0.95407703 | 4.6251 | 4.6593 |
| 2028-12-20 | 2.016 | 0.91095369 | 4.6251 | 4.6252 |
| 2029-12-19 | 3.014 | 0.87014544 | 4.6154 | 4.5958 |
| 2031-12-19 | 5.014 | 0.79340130 | 4.6159 | 4.6166 |
| 2033-12-21 | 7.022 | 0.71928001 | 4.6925 | 4.8839 |
| 2036-12-19 | 10.019 | 0.61714646 | 4.8173 | 5.1095 |
| 2046-12-19 | 20.025 | 0.34143940 | 5.3663 | 5.9161 |
| 2056-12-20 | 30.036 | 0.20615853 | 5.2575 | 5.0397 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.53 |
| 2M | -0.00 |
| 3M | 0.01 |
| 4M | -0.14 |
| 6M | 2.41 |
| 1Y | -989.23 |
| 2Y | -28,631.09 |
| 3Y | 6,351.48 |
| 5Y | -11,200.53 |
| 7Y | 45,909.79 |
| 10Y | 62,982.12 |
| 20Y | 63,194.73 |
| 30Y | -57,800.62 |
| Parallel | 79,809.39 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-14, from the latest yield curve data zip, with SONIA fixings to 2026-12-11. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 2Y 0.0005 |
| USD par quotes day change (warn) | warn | ok | largest 2Y 0.0005 |
| SOFR level | fail | ok | 2026-12-14: 0.0414 |
| SOFR day change | fail | ok | 0.0001 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0001 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.206159, max 0.995599 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0435115, max 0.0536631 |
| USD curve forwards in band | fail | ok | min 0.0435115, max 0.0591612 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,809.40 vs DV01 79,809.39 |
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
