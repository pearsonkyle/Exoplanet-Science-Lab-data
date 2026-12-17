# Kepler-893

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164830125 | 3 | 2 min | 47,480 | 2460480 to 2460559 |
| Kepler | kplr008082001 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-893 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.14) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 51.3) | — | 0.02443 +0.00057 −0.00062 | 87.77 +0.49 −0.44 | 0.513 +0.073 −0.092 | 13.15 +0.72 −0.69 | 3.271 +0.057 −0.060 | 597 +28 −30 | ok, 172 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 195 transits folded at one period: T0 2455802.69116 ± 0.00268, P 6.3385293 ± 0.0000475 d, 612 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-893 b folded, Kepler](figures/Kepler-893_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-893 b subtracted; 47,208 points over 79.3176 d, white noise 36640 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.13904 d | 66960 | 1.22 | 9.46 | 1 |  (1 transit with data) |
| 38.81603 d | 53110 | 1.38 | 8.246 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 13.19738 d | 26040 | 1.25 | 7.704 | 4 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 4, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (9711 and 42530 ppm): an eclipsing binary at 26.3948 d?) |
| 10.88567 d | 24030 | 1.08 | 7.389 | 5 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 5, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (37159 and 15701 ppm): an eclipsing binary at 21.7713 d?) |
| 11.4179 d | 21710 | 1.1 | 7.342 | 6 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 5, 6.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-893 b subtracted; 54,771 points over 1238.54 d, white noise 347.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.97003 d | 139 | 1.22 | 5.573 | 48 | candidate |
| 2.469345 d | 104.8 | 0.433 | 5.367 | 0 |  (0 transits with data) |
| 2.12022 d | 125.3 | 0.241 | 5.125 | 0 |  (0 transits with data) |
| 4.240405 d | 67.82 | 1.58 | 5.069 | 259 | alias |
| 1.451383 d | 76.55 | 0.421 | 5.055 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

