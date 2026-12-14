# Kepler-1126

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352013661 | 4 | 2 min | 64,263 | 2460313 to 2460559 |
| Kepler | kplr009205938 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1126 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.64) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 11 | 20.7 | 0.01729 +0.00056 −0.00054 | 89.83 +0.12 −0.12 | 0.297 +0.173 −0.205 | 99.50 +4.71 −7.12 | 8.081 +0.236 −0.232 | 299 +20 −18 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.64; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.3 yr; T0 2455766.899685 ± 0.004040, P 108.59374734 ± 1.3e-3 d; χ²ᵣ 0.4208, scatter 12.33 min (median error 20.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 225300 ± 234000 ms/yr (ΔBIC 1.472).

![O − C of Kepler-1126 b](figures/Kepler-1126_b_oc.svg)

![Kepler-1126 b folded, Kepler](figures/Kepler-1126_b_kepler_fold.svg)

## Kepler-1126 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | not recovered (fold SNR 6.45) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.45; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1126 b, Kepler-1126 c subtracted; 63,918 points over 246.343 d, white noise 10080 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.25239 d | 11940 | 1.61 | 10.92 | 3 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 1, -4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.7σ (4455 and 17196 ppm): an eclipsing binary at 86.5048 d?) |
| 57.66985 d | 12230 | 1.75 | 10.92 | 3 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 4, -4.8σ; another planet's transit or a gap's edge?)) |
| 34.6015 d | 10960 | 1.67 | 10.2 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (6837 and 21503 ppm): an eclipsing binary at 69.2030 d?) |
| 62.54778 d | 14540 | 1.48 | 10.05 | 2 | untested (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 3, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.0σ (7252 and 21669 ppm): an eclipsing binary at 125.0956 d?) |
| 64.19461 d | 13190 | 1.9 | 9.771 | 2 | untested (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (6530 and 20729 ppm): an eclipsing binary at 128.3892 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1126 b, Kepler-1126 c subtracted; 64,578 points over 1459.43 d, white noise 172.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.45481 d | 135.7 | 1.86 | 6.009 | 19 | candidate |
| 4.420817 d | 55.58 | 0.712 | 5.948 | 0 |  (0 transits with data) |
| 31.94807 d | 112.8 | 1.27 | 5.808 | 21 | candidate |
| 63.89997 d | 99.05 | 3.2 | 5.666 | 20 | candidate |
| 2.433921 d | 40.66 | 0.584 | 5.288 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

