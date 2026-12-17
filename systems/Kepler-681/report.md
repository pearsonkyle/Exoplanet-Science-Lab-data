# Kepler-681

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299217986 | 7 | 2 min | 106,255 | 2460286 to 2460584 |
| Kepler | kplr012404086 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-681 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | 43 | 9.98 | 0.03846 +0.00071 −0.00071 | 89.16 +0.08 −0.08 | 0.661 +0.035 −0.040 | 45.07 +1.82 −1.76 | 3.580 +0.070 −0.060 | 1479 +55 −54 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 43 times over 3.9 yr; T0 2455668.913575 ± 0.001040, P 26.39432358 ± 6.2e-5 d; χ²ᵣ 1.122, scatter 14.92 min (median error 9.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): -9852 ± 10800 ms/yr (ΔBIC 2.825).

![O − C of Kepler-681 b](figures/Kepler-681_b_oc.svg)

**Velocities:** no velocities.

![Kepler-681 b folded, Kepler](figures/Kepler-681_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-681 b subtracted; 105,605 points over 298.536 d, white noise 23450 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.57768 d | 17090 | 6.56 | 7.699 | 3 | threshold (single event: one transit carries 65% of the SNR²) |
| 61.93872 d | 18190 | 5.9 | 7.115 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 52.14166 d | 17420 | 5.44 | 6.907 | 3 | alias (single event: one transit carries 86% of the SNR²) |
| 58.63961 d | 20890 | 3.85 | 6.736 | 1 |  (1 transit with data) |
| 0.9928383 d | 4329 | 0.289 | 6.164 | 151 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-681 b subtracted; 64,579 points over 1459.45 d, white noise 477.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.71838 d | 176.3 | 1.49 | 5.866 | 101 | candidate |
| 19.86577 d | 331.6 | 0.651 | 5.7 | 0 |  (0 transits with data) |
| 6.489836 d | 163.7 | 0.786 | 5.555 | 0 |  (0 transits with data) |
| 17.78664 d | 214.9 | 1.25 | 5.503 | 40 | candidate |
| 21.2388 d | 211.6 | 1.49 | 5.451 | 62 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

