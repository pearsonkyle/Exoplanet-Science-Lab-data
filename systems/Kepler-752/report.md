# Kepler-752

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137548225 | 2 | 2 min | 35,342 | 2460313 to 2460367 |
| Kepler | kplr002716853 | 16 | 29 min | 63,171 | 2455003 to 2456424 |

## Kepler-752 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 22.4) | — | 0.02702 +0.00081 −0.00073 | 89.48 +0.33 −0.30 | 0.284 +0.138 −0.176 | 30.74 +1.33 −1.36 | 4.579 +0.143 −0.125 | 730 +45 −39 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455706.97825 ± 0.0039, P 18.8274872 ± 0.000179 d, 718 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-752 b folded, Kepler](figures/Kepler-752_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-752 b subtracted; 35,132 points over 54.5766 d, white noise 56190 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.14158 d | 57620 | 0.451 | 6.436 | 4 | candidate |
| 4.836452 d | 17760 | 1.94 | 6.357 | 10 | candidate |
| 15.44171 d | 33980 | 1.07 | 5.841 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 13.44949 d | 28370 | 1.48 | 5.664 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 13.73239 d | 49160 | 0.933 | 5.614 | 2 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-752 b subtracted; 63,001 points over 1421.19 d, white noise 781.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.83162 d | 578.2 | 2.98 | 7.233 | 18 | threshold |
| 11.59084 d | 343.2 | 0.834 | 5.877 | 0 |  (0 transits with data) |
| 3.382409 d | 165.2 | 1.01 | 5.694 | 23 | candidate |
| 11.76616 d | 201.9 | 2.12 | 5.464 | 112 | candidate |
| 1.691185 d | 157 | 0.513 | 5.42 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

