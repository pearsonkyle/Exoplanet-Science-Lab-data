# Kepler-1897

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138645719 | 1 | 2 min | 18,787 | 2460313 to 2460340 |
| Kepler | kplr004067925 | 13 | 29 min | 50,193 | 2455003 to 2456424 |

## Kepler-1897 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 12) | — | 0.02595 +0.00168 −0.00156 | 89.27 +0.39 −0.26 | 0.579 +0.130 −0.275 | 45.12 +5.88 −5.03 | 3.486 +0.249 −0.271 | 673 +90 −79 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455706.03775 ± 0.0027, P 24.2205066 ± 0.000159 d, 649 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1897 b folded, Kepler](figures/Kepler-1897_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1897 b subtracted; 18,703 points over 26.6622 d, white noise 98330 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5872192 d | 36090 | 0.26 | 5.962 | 43 | candidate |
| 10.85648 d | 111900 | 0.565 | 5.89 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 7.308562 d | 90150 | 0.494 | 5.423 | 3 | alias |
| 2.840674 d | 48610 | 0.516 | 5.173 | 9 | candidate |
| 7.535577 d | 82050 | 0.541 | 5.161 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1897 b subtracted; 50,052 points over 1421.19 d, white noise 814.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.61262 d | 698.2 | 1.37 | 6.238 | 16 | candidate (one transit deviates (epoch 32, 4.0σ; another planet's transit or a gap's edge?)) |
| 87.22231 d | 778.5 | 2.33 | 6.202 | 11 | candidate |
| 1.247154 d | 144.3 | 0.852 | 6.121 | 0 |  (0 transits with data) |
| 21.81524 d | 503.4 | 1.1 | 5.767 | 13 | unstable |
| 16.26826 d | 452.4 | 0.921 | 5.708 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

