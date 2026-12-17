# Kepler-853

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48419201 | 11 | 30 min, 2 min | 138,521 | 2458683 to 2460559 |
| Kepler | kplr011336883 | 21 | 29 min, 59 s | 481,111 | 2454954 to 2456424 |

## Kepler-853 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | not recovered (fold SNR 2.22) | — | — | — | — | — | — | — | not run |
| Kepler | 147 | folded (SNR 26.5) | — | 0.00938 +0.00029 −0.00026 | 89.10 +0.60 −0.78 | 0.183 +0.150 −0.122 | 11.57 +0.34 −0.38 | 4.666 +0.130 −0.123 | 88 +6 −5 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 162 transits folded at one period: T0 2455685.57063 ± 0.00398, P 7.1689521 ± 0.0000673 d, 90.2 ppm in the fold.

Kepler fit: 78 of 155 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-853 b folded, Kepler](figures/Kepler-853_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-853 b subtracted; 137,842 points over 1875.82 d, white noise 2794 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.1764 d | 1269 | 5.53 | 8.256 | 3 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 22, -3.4σ; another planet's transit or a gap's edge?)) |
| 55.88856 d | 1139 | 5.56 | 8.173 | 4 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 12, 2.6σ; another planet's transit or a gap's edge?)) |
| 63.64186 d | 1221 | 8.45 | 7.314 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 54.89394 d | 800 | 6.62 | 6.12 | 5 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 30, 2.7σ; another planet's transit or a gap's edge?)) |
| 8.408703 d | 220.4 | 8.74 | 5.984 | 33 | alias (one transit deviates (epoch 197, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-853 b subtracted; 479,364 points over 1470.42 d, white noise 87.01 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.48236 d | 82.16 | 4.29 | 6.23 | 11 | candidate |
| 21.86088 d | 27.52 | 7.83 | 5.917 | 52 | alias |
| 3.392655 d | 31.11 | 0.626 | 5.732 | 91 | alias |
| 5.134946 d | 24 | 1.75 | 5.708 | 206 | candidate |
| 1.739089 d | 5.838 | 13.2 | 5.658 | 629 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

