# Recorder gaps

Business days Monday to Friday up to 2026-12-08, holidays from code/tools/recorder/holidays.txt. A gap is a day with no successful recording in any log given.

| Series | From | Expected | Missing | Longest run of unchanged bytes |
|---|---|---:|---|---:|
| recorder/bls-cpi-u-nsa | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/boe-sonia | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/cftc-cot-disaggregated | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 3 |
| recorder/ecb-aaa-yield-curve | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/ecb-estr | 2026-11-07 | 20 | 2026-11-10, 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/ecb-reference-rates | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/eia-ng-bulk | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 2 |
| recorder/eurostat-hicp | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-08 | 5 |
| recorder/fiscaldata-treasury-auctions | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 8 |
| recorder/frb-h10 | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 4 |
| recorder/nyfed-bgcr | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/nyfed-sofr | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/nyfed-tgcr | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| recorder/ons-chaw | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 5 |
| recorder/ons-d7bt | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 5 |
| recorder/ons-l522 | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 5 |
| recorder/us-treasury-bill-rates | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-02, 2026-12-03, 2026-12-07 | 0 |
| recorder/us-treasury-par-yields | 2026-11-07 | 20 | 2026-11-23, 2026-11-30, 2026-12-02, 2026-12-03, 2026-12-07 | 0 |
| recorder/us-treasury-real-yields | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-02, 2026-12-03, 2026-12-07 | 0 |
| study/R3-01 | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 1 |
| study/R3-02 | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 0 |
| study/R3-03 | 2026-11-09 | 20 | 2026-11-23, 2026-11-30, 2026-12-07 | 1 |

Prereg inputs and study rows missing on a business day (any age fails): R3-01 recorder/us-treasury-par-yields 2026-11-23, R3-01 recorder/us-treasury-par-yields 2026-11-30, R3-01 recorder/us-treasury-par-yields 2026-12-02, R3-01 recorder/us-treasury-par-yields 2026-12-03, R3-01 recorder/us-treasury-par-yields 2026-12-07, R3-01 study/R3-01 2026-11-23, R3-01 study/R3-01 2026-11-30, R3-01 study/R3-01 2026-12-07, R3-02 recorder/nyfed-bgcr 2026-11-23, R3-02 recorder/nyfed-bgcr 2026-11-30, R3-02 recorder/nyfed-bgcr 2026-12-07, R3-02 recorder/nyfed-sofr 2026-11-23, R3-02 recorder/nyfed-sofr 2026-11-30, R3-02 recorder/nyfed-sofr 2026-12-07, R3-02 recorder/nyfed-tgcr 2026-11-23, R3-02 recorder/nyfed-tgcr 2026-11-30, R3-02 recorder/nyfed-tgcr 2026-12-07, R3-02 recorder/us-treasury-bill-rates 2026-11-23, R3-02 recorder/us-treasury-bill-rates 2026-11-30, R3-02 recorder/us-treasury-bill-rates 2026-12-02, R3-02 recorder/us-treasury-bill-rates 2026-12-03, R3-02 recorder/us-treasury-bill-rates 2026-12-07, R3-02 study/R3-02 2026-11-23, R3-02 study/R3-02 2026-11-30, R3-02 study/R3-02 2026-12-07, R3-03 recorder/bls-cpi-u-nsa 2026-11-23, R3-03 recorder/bls-cpi-u-nsa 2026-11-30, R3-03 recorder/bls-cpi-u-nsa 2026-12-07, R3-03 recorder/us-treasury-par-yields 2026-11-23, R3-03 recorder/us-treasury-par-yields 2026-11-30, R3-03 recorder/us-treasury-par-yields 2026-12-02, R3-03 recorder/us-treasury-par-yields 2026-12-03, R3-03 recorder/us-treasury-par-yields 2026-12-07, R3-03 recorder/us-treasury-real-yields 2026-11-23, R3-03 recorder/us-treasury-real-yields 2026-11-30, R3-03 recorder/us-treasury-real-yields 2026-12-02, R3-03 recorder/us-treasury-real-yields 2026-12-03, R3-03 recorder/us-treasury-real-yields 2026-12-07, R3-03 study/R3-03 2026-11-23, R3-03 study/R3-03 2026-11-30, R3-03 study/R3-03 2026-12-07

Recent gaps (last 3 business days): recorder/bls-cpi-u-nsa 2026-12-07, recorder/boe-sonia 2026-12-07, recorder/cftc-cot-disaggregated 2026-12-07, recorder/ecb-aaa-yield-curve 2026-12-07, recorder/ecb-estr 2026-12-07, recorder/ecb-reference-rates 2026-12-07, recorder/eia-ng-bulk 2026-12-07, recorder/eurostat-hicp 2026-12-07, recorder/eurostat-hicp 2026-12-08, recorder/fiscaldata-treasury-auctions 2026-12-07, recorder/frb-h10 2026-12-07, recorder/nyfed-bgcr 2026-12-07, recorder/nyfed-sofr 2026-12-07, recorder/nyfed-tgcr 2026-12-07, recorder/ons-chaw 2026-12-07, recorder/ons-d7bt 2026-12-07, recorder/ons-l522 2026-12-07, recorder/us-treasury-bill-rates 2026-12-07, recorder/us-treasury-par-yields 2026-12-07, recorder/us-treasury-real-yields 2026-12-07, study/R3-01 2026-12-07, study/R3-02 2026-12-07, study/R3-03 2026-12-07
New since the previous run (these fail): recorder/bls-cpi-u-nsa 2026-12-07, recorder/boe-sonia 2026-12-07, recorder/cftc-cot-disaggregated 2026-12-07, recorder/ecb-aaa-yield-curve 2026-12-07, recorder/ecb-estr 2026-12-07, recorder/ecb-reference-rates 2026-12-07, recorder/eia-ng-bulk 2026-12-07, recorder/eurostat-hicp 2026-12-07, recorder/eurostat-hicp 2026-12-08, recorder/fiscaldata-treasury-auctions 2026-12-07, recorder/frb-h10 2026-12-07, recorder/nyfed-bgcr 2026-12-07, recorder/nyfed-sofr 2026-12-07, recorder/nyfed-tgcr 2026-12-07, recorder/ons-chaw 2026-12-07, recorder/ons-d7bt 2026-12-07, recorder/ons-l522 2026-12-07, recorder/us-treasury-bill-rates 2026-12-07, recorder/us-treasury-par-yields 2026-12-07, recorder/us-treasury-real-yields 2026-12-07, study/R3-01 2026-12-07, study/R3-02 2026-12-07, study/R3-03 2026-12-07
