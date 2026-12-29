# EOD curves: 2026-12-28

Result: **PASS** (39 checks, 0 failed, 1 warnings). Generated 2026-12-29T00:08Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-28, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-02-02 | 0.099 | 0.99565736 | 4.4125 | 4.4125 |
| 2027-03-02 | 0.175 | 0.99206575 | 4.5430 | 4.7108 |
| 2027-04-01 | 0.258 | 0.98839157 | 4.5339 | 4.5144 |
| 2027-05-04 | 0.348 | 0.98411683 | 4.6015 | 4.7940 |
| 2027-07-02 | 0.510 | 0.97658944 | 4.6486 | 4.7501 |
| 2028-01-03 | 1.016 | 0.95332532 | 4.7026 | 4.7569 |
| 2029-01-03 | 2.019 | 0.90758611 | 4.8023 | 4.9033 |
| 2030-01-03 | 3.019 | 0.86506631 | 4.8009 | 4.7982 |
| 2032-01-02 | 5.016 | 0.78515610 | 4.8216 | 4.8528 |
| 2034-01-04 | 7.025 | 0.70887769 | 4.8981 | 5.0891 |
| 2037-01-02 | 10.022 | 0.60520039 | 5.0110 | 5.2756 |
| 2047-01-03 | 20.030 | 0.32797130 | 5.5658 | 6.1213 |
| 2057-01-03 | 30.038 | 0.19436573 | 5.4531 | 5.2275 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -9.36 |
| 2M | -0.00 |
| 3M | 0.01 |
| 4M | -0.06 |
| 6M | 2.22 |
| 1Y | -984.40 |
| 2Y | -28,489.75 |
| 3Y | 6,339.46 |
| 5Y | -11,124.33 |
| 7Y | 45,561.46 |
| 10Y | 62,464.81 |
| 20Y | 62,101.98 |
| 30Y | -56,462.90 |
| Parallel | 79,399.12 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-17, from the latest yield curve data zip, with SONIA fixings to 2026-12-22. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 3M 0.0004 |
| USD par quotes day change (warn) | warn | ok | largest 3M 0.0004 |
| SOFR level | fail | ok | 2026-12-24: 0.0422 |
| SOFR day change | fail | ok | 0.0003 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0003 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.194366, max 0.995657 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0441254, max 0.0556576 |
| USD curve forwards in band | fail | ok | min 0.0441254, max 0.061213 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,399.13 vs DV01 79,399.12 |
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
