# Recorder gaps

Business days Monday to Friday up to 2026-12-31, holidays from code/tools/recorder/holidays.txt. A gap is a day with no successful recording in any log given.

| Series | From | Expected | Missing | Longest run of unchanged bytes |
|---|---|---:|---|---:|
| recorder/bls-cpi-u-nsa | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/boe-sonia | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/cftc-cot-disaggregated | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 3 |
| recorder/ecb-aaa-yield-curve | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/ecb-estr | 2026-11-07 | 36 | 2026-11-10, 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/ecb-reference-rates | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/eia-ng-bulk | 2026-11-07 | 36 | 2026-12-07, 2026-12-14, 2026-12-21, 2026-12-22, 2026-12-23, 2026-12-24, 2026-12-28, 2026-12-29, 2026-12-30, 2026-12-31 ... | 2 |
| recorder/eurostat-hicp | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 8 |
| recorder/fiscaldata-treasury-auctions | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 12 |
| recorder/frb-h10 | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 4 |
| recorder/nyfed-bgcr | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/nyfed-sofr | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/nyfed-tgcr | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| recorder/ons-chaw | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 10 |
| recorder/ons-d7bt | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 10 |
| recorder/ons-l522 | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 10 |
| recorder/us-treasury-bill-rates | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-02, 2026-12-03, 2026-12-07, 2026-12-14 | 1 |
| recorder/us-treasury-par-yields | 2026-11-07 | 36 | 2026-11-23, 2026-11-30, 2026-12-02, 2026-12-03, 2026-12-07, 2026-12-14 | 1 |
| recorder/us-treasury-real-yields | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-02, 2026-12-03, 2026-12-07, 2026-12-14 | 1 |
| study/R3-01 | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 1 |
| study/R3-02 | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 0 |
| study/R3-03 | 2026-11-09 | 36 | 2026-11-23, 2026-11-30, 2026-12-07, 2026-12-14 | 1 |

Prereg inputs and study rows missing on a business day (any age fails): R3-01 recorder/us-treasury-par-yields 2026-11-23, R3-01 recorder/us-treasury-par-yields 2026-11-30, R3-01 recorder/us-treasury-par-yields 2026-12-02, R3-01 recorder/us-treasury-par-yields 2026-12-03, R3-01 recorder/us-treasury-par-yields 2026-12-07, R3-01 recorder/us-treasury-par-yields 2026-12-14, R3-01 study/R3-01 2026-11-23, R3-01 study/R3-01 2026-11-30, R3-01 study/R3-01 2026-12-07, R3-01 study/R3-01 2026-12-14, R3-02 recorder/nyfed-bgcr 2026-11-23, R3-02 recorder/nyfed-bgcr 2026-11-30, R3-02 recorder/nyfed-bgcr 2026-12-07, R3-02 recorder/nyfed-bgcr 2026-12-14, R3-02 recorder/nyfed-sofr 2026-11-23, R3-02 recorder/nyfed-sofr 2026-11-30, R3-02 recorder/nyfed-sofr 2026-12-07, R3-02 recorder/nyfed-sofr 2026-12-14, R3-02 recorder/nyfed-tgcr 2026-11-23, R3-02 recorder/nyfed-tgcr 2026-11-30, R3-02 recorder/nyfed-tgcr 2026-12-07, R3-02 recorder/nyfed-tgcr 2026-12-14, R3-02 recorder/us-treasury-bill-rates 2026-11-23, R3-02 recorder/us-treasury-bill-rates 2026-11-30, R3-02 recorder/us-treasury-bill-rates 2026-12-02, R3-02 recorder/us-treasury-bill-rates 2026-12-03, R3-02 recorder/us-treasury-bill-rates 2026-12-07, R3-02 recorder/us-treasury-bill-rates 2026-12-14, R3-02 study/R3-02 2026-11-23, R3-02 study/R3-02 2026-11-30, R3-02 study/R3-02 2026-12-07, R3-02 study/R3-02 2026-12-14, R3-03 recorder/bls-cpi-u-nsa 2026-11-23, R3-03 recorder/bls-cpi-u-nsa 2026-11-30, R3-03 recorder/bls-cpi-u-nsa 2026-12-07, R3-03 recorder/bls-cpi-u-nsa 2026-12-14, R3-03 recorder/us-treasury-par-yields 2026-11-23, R3-03 recorder/us-treasury-par-yields 2026-11-30, R3-03 recorder/us-treasury-par-yields 2026-12-02, R3-03 recorder/us-treasury-par-yields 2026-12-03, R3-03 recorder/us-treasury-par-yields 2026-12-07, R3-03 recorder/us-treasury-par-yields 2026-12-14, R3-03 recorder/us-treasury-real-yields 2026-11-23, R3-03 recorder/us-treasury-real-yields 2026-11-30, R3-03 recorder/us-treasury-real-yields 2026-12-02, R3-03 recorder/us-treasury-real-yields 2026-12-03, R3-03 recorder/us-treasury-real-yields 2026-12-07, R3-03 recorder/us-treasury-real-yields 2026-12-14, R3-03 study/R3-03 2026-11-23, R3-03 study/R3-03 2026-11-30 ...

Recent gaps (last 3 business days): recorder/eia-ng-bulk 2026-12-29, recorder/eia-ng-bulk 2026-12-30, recorder/eia-ng-bulk 2026-12-31
New since the previous run (these fail): recorder/eia-ng-bulk 2026-12-31
