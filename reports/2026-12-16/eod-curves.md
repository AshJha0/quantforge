# EOD curves: 2026-12-16

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-17T19:38Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-16, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-21 | 0.099 | 0.99571739 | 4.3514 | 4.3514 |
| 2027-02-22 | 0.186 | 0.99174719 | 4.4482 | 4.5571 |
| 2027-03-22 | 0.263 | 0.98843597 | 4.4224 | 4.3596 |
| 2027-04-21 | 0.345 | 0.98448108 | 4.5308 | 4.8778 |
| 2027-06-23 | 0.518 | 0.97652045 | 4.5885 | 4.7039 |
| 2027-12-22 | 1.016 | 0.95389646 | 4.6437 | 4.7010 |
| 2028-12-20 | 2.014 | 0.91034892 | 4.6644 | 4.6856 |
| 2029-12-20 | 3.014 | 0.86912458 | 4.6544 | 4.6341 |
| 2031-12-22 | 5.019 | 0.79041328 | 4.6860 | 4.7336 |
| 2033-12-21 | 7.019 | 0.71587021 | 4.7620 | 4.9529 |
| 2036-12-22 | 10.025 | 0.61342247 | 4.8750 | 5.1388 |
| 2046-12-20 | 20.025 | 0.33739008 | 5.4259 | 5.9781 |
| 2056-12-20 | 30.033 | 0.20259283 | 5.3160 | 5.0962 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.48 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.03 |
| 6M | 1.15 |
| 1Y | -992.07 |
| 2Y | -28,581.58 |
| 3Y | 6,350.61 |
| 5Y | -11,183.93 |
| 7Y | 45,818.34 |
| 10Y | 62,798.51 |
| 20Y | 62,876.72 |
| 30Y | -57,395.76 |
| Parallel | 79,682.48 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-16, from the latest yield curve data zip, with SONIA fixings to 2026-12-15. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 5Y 0.0007 |
| USD par quotes day change (warn) | warn | ok | largest 5Y 0.0007 |
| SOFR level | fail | ok | 2026-12-16: 0.0418 |
| SOFR day change | fail | ok | 0.0002 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0002 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.202593, max 0.995717 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0435141, max 0.0542589 |
| USD curve forwards in band | fail | ok | min 0.0435141, max 0.0597814 |
| USD fixing vs shortest quote | warn | ok | -0.0012 vs ±0.0075 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,682.48 vs DV01 79,682.48 |
| SONIA level | fail | ok | 2026-12-15: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 12 days, nominal 12 days |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-16, SONIA 2026-12-15 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
