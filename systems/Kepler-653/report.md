# Kepler-653

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123445166 | 12 | 30 min, 10 min, 2 min | 102,137 | 2458683 to 2460559 |
| Kepler | kplr009873254 | 18 | 29 min, 59 s | 91,546 | 2454954 to 2456424 |

## Kepler-653 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 1.7) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 32.5) | — | 0.01677 +0.00039 −0.00037 | 87.78 +0.14 −0.12 | 0.815 +0.017 −0.021 | 21.09 +0.85 −0.74 | 3.244 +0.072 −0.064 | 281 +13 −12 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455685.33802 ± 0.00274, P 14.7075035 ± 0.000095 d, 224 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-653 b folded, Kepler](figures/Kepler-653_b_kepler_fold.svg)

## Kepler-653 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 326 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 1444 | folded (SNR 13) | — | 0.00649 +0.00657 −0.00198 | 79.29 +7.49 −12.75 | 0.611 +0.694 −0.432 | 3.28 +0.13 −0.12 | 1.695 +0.413 −1.695 | 42 +129 −22 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1545 transits folded at one period: T0 2455689.12253 ± 0.00117, P 0.9003770 ± 0.00000249 d, 33.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-653 c folded, Kepler](figures/Kepler-653_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-653 b, Kepler-653 c subtracted; 101,569 points over 1875.84 d, white noise 3590 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.2. Listed: 72.67474 d (71740 ppm, SNR 58.35, 2 transits); 28.03198 d (29610 ppm, SNR 36.16, 3 transits); 5.604838 d (10680 ppm, SNR 22.73, 19 transits); 9.334904 d (5602 ppm, SNR 17.32, 27 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.85287 d | 128800 | 0.486 | 66.4 | 1 | threshold (1 transit with data) |
| 94.35531 d | 161100 | 0.369 | 65.25 | 0 | threshold (0 transits with data) |
| 72.67474 d | 71740 | 0.369 | 58.35 | 2 | threshold (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 10, 43.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 53.2σ; odd/even depths differ by 42.1σ (42495 and 163119 ppm): an eclipsing binary at 145.3495 d?) |
| 28.03198 d | 29610 | 0.431 | 36.16 | 3 | threshold (odd/even depths differ by 13.1σ (23750 and 45524 ppm): an eclipsing binary at 56.0640 d?; odd/even transits offset by 14.5 min (22.6σ): an eccentric eclipsing binary at 56.0640 d?) |
| 14.01446 d | 18800 | 0.286 | 29.45 | 5 | unstable (odd/even depths differ by 26.9σ (36515 and 2476 ppm): an eclipsing binary at 28.0289 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-653 b, Kepler-653 c subtracted; 91,262 points over 1470.42 d, white noise 140.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.58362 d | 79.11 | 1.88 | 6.115 | 40 | alias |
| 16.79158 d | 52.71 | 2.17 | 5.946 | 74 | alias |
| 13.03122 d | 39.43 | 2.36 | 5.355 | 99 | alias |
| 4.960245 d | 33.74 | 1.22 | 5.295 | 121 | candidate |
| 0.9005365 d | 19.15 | 0.617 | 5.036 | 22 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

