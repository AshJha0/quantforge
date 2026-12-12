# EOD curves: 2026-12-11

Result: **PASS** (39 checks, 0 failed, 0 warnings). Generated 2026-12-12T07:33Z by `tools/workflows/`. Batch command: rust `quantforge --batch`.


## USD

USD proxy curve: Treasury par yields bootstrapped with SOFR OIS conventions. Not a SOFR swap curve. As of 2026-12-11, 13 tenors. Implementation: rust.
| Pillar | t (y) | DF | Zero (cc, %) | Fwd to pillar (%) |
|---|---|---|---|---|
| 2027-01-20 | 0.110 | 0.99525342 | 4.3416 | 4.3416 |
| 2027-02-18 | 0.189 | 0.99167487 | 4.4223 | 4.5337 |
| 2027-03-17 | 0.263 | 0.98848672 | 4.4028 | 4.3531 |
| 2027-04-19 | 0.353 | 0.98421248 | 4.5026 | 4.7930 |
| 2027-06-17 | 0.515 | 0.97679909 | 4.5575 | 4.6775 |
| 2027-12-17 | 1.016 | 0.95390575 | 4.6427 | 4.7303 |
| 2028-12-19 | 2.025 | 0.90935183 | 4.6933 | 4.7443 |
| 2029-12-19 | 3.025 | 0.86819652 | 4.6728 | 4.6314 |
| 2031-12-17 | 5.019 | 0.79048968 | 4.6841 | 4.7012 |
| 2033-12-19 | 7.027 | 0.71564993 | 4.7609 | 4.9527 |
| 2036-12-17 | 10.025 | 0.61492808 | 4.8505 | 5.0608 |
| 2046-12-19 | 20.036 | 0.33966969 | 5.3893 | 5.9288 |
| 2056-12-19 | 30.044 | 0.20565681 | 5.2641 | 5.0135 |


### USD key-rate risk, sample book

50 synthetic SOFR swaps from `tools/workflows/sample_book.py` (seed 20261107, book sha256 `49456317fff9f842`), fixed rates at par ± up to 100 bp. Figures in USD per 1 bp, sign per `risk.ois.dv01`.
| Key rate | DV01 (USD/bp) |
|---|---|
| 1M | -19.00 |
| 2M | -0.00 |
| 3M | 0.00 |
| 4M | -0.03 |
| 6M | 1.12 |
| 1Y | -984.55 |
| 2Y | -28,566.84 |
| 3Y | 6,353.52 |
| 5Y | -11,173.30 |
| 7Y | 45,761.83 |
| 10Y | 62,793.02 |
| 20Y | 62,987.99 |
| 30Y | -57,585.59 |
| Parallel | 79,568.16 |


## GBP

Reference: Bank of England fitted OIS spot curve (50 maturities) and nominal government spot curve (79 maturities) for 2026-12-10, from the latest yield curve data zip, with SONIA fixings to 2026-12-09. Only pass or fail is published: the curves are Bank copyright, licensed here for internal non-commercial use only, and raw SONIA may not be redistributed until the Bank answers (`tools/recorder/sources.json`); the zip is fetched per run and no raw copy is kept. The library does not build its own GBP curve: free data has no SONIA swap quotes to bootstrap from.

## Checks

| Check | Level | Result | Detail |
|---|---|---|---|
| USD par quotes quote levels | fail | ok | outside band: none |
| USD par quotes adjacent tenor gaps | warn | ok | none |
| USD par quotes day change | fail | ok | largest 5Y 0.0005 |
| USD par quotes day change (warn) | warn | ok | largest 5Y 0.0005 |
| SOFR level | fail | ok | 2026-12-10: 0.0415 |
| SOFR day change | fail | ok | 0.0024 vs 0.01 |
| SOFR day change (warn) | warn | ok | 0.0024 vs 0.0025 |
| USD bootstrap | fail | ok | ok |
| USD curve discount factors in band | fail | ok | min 0.205657, max 0.995253 |
| USD curve discount factors non-increasing | warn | ok | rises after none |
| USD curve zero rates in band | fail | ok | min 0.0434157, max 0.0538931 |
| USD curve forwards in band | fail | ok | min 0.0434157, max 0.0592882 |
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
| USD sum of key rates vs parallel DV01 | warn | ok | sum 79,568.17 vs DV01 79,568.16 |
| SONIA level | fail | ok | 2026-12-09: value withheld |
| SONIA day change | fail | ok | value withheld vs 0.01 |
| SONIA day change (warn) | warn | ok | value withheld vs 0.0025 |
| GBP BoE curves read | fail | ok | OIS 8 days, nominal 8 days |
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
| GBP BoE curve date vs SONIA | warn | ok | BoE 2026-12-10, SONIA 2026-12-09 |

## Data notices

- Source: US Department of the Treasury.
- The SOFR data is subject to the Terms of Use posted at newyorkfed.org. The New York Fed is not responsible for publication of the SOFR data by QuantForge, does not sanction or endorse any particular republication, and has no liability for your use. QuantForge is not affiliated with the New York Fed. The New York Fed does not sanction, endorse, or recommend any products or services offered by QuantForge. The Secured Overnight Financing Rate (SOFR) Data are calculated using data provided under a license granted to the New York Fed by DTCC Solutions LLC ("Solutions"), an affiliate of The Depository Trust & Clearing Corporation. Solutions, its affiliates, and third parties from which they obtained data have no liability for the content of this material.
- SONIA and/or SONIA Compounded Index data licensed under the Open Government Licence v3.0 and copyright the Governor and Company of the Bank of England. The trade marks "Bank of England" and "SONIA" are registered trade marks of the Bank of England.
- Yield curve data: Bank of England (sources: Bloomberg Finance L.P., Tradeweb and Bank calculations), https://www.bankofengland.co.uk/statistics/yield-curves. Used for internal checks; no values are reproduced.
