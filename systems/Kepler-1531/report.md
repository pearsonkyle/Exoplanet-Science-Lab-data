# Kepler-1531

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120424814 | 9 | 30 min, 10 min, 2 min | 82,792 | 2458683 to 2460533 |
| Kepler | kplr004242692 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1531 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 198 | not recovered (fold SNR 4.24) | — | — | — | — | — | — | — | not run |
| Kepler | 1189 | folded (SNR 29.1) | — | 0.00742 +0.00043 −0.00035 | 83.42 +4.84 −5.99 | 0.399 +0.247 −0.287 | 3.43 +0.36 −0.48 | 2.341 +0.165 −0.137 | 55 +7 −5 | ok, 273 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1269 transits folded at one period: T0 2455688.43940 ± 0.0019, P 1.1385465 ± 0.00000509 d, 58.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1531 b folded, Kepler](figures/Kepler-1531_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1531 b subtracted; 82,356 points over 1849.77 d, white noise 3773 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.4. Listed: 88.66185 d (15960 ppm, SNR 18.58, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.66185 d | 15960 | 4.82 | 18.58 | 2 | threshold (single event: one transit carries 92% of the SNR²; odd/even depths differ by 10.7σ (16864 and 4538 ppm): an eclipsing binary at 177.3237 d?) |
| 70.41856 d | 7161 | 4.96 | 15.1 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 4, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.8σ; odd/even depths differ by 11.8σ (3862 and 16522 ppm): an eclipsing binary at 140.8371 d?) |
| 86.98632 d | 5317 | 4.57 | 14.34 | 3 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 3, 12.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.3σ (17264 and 3282 ppm): an eclipsing binary at 173.9726 d?) |
| 90.32511 d | 13060 | 2.3 | 14.14 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 8.3σ; another planet's transit or a gap's edge?)) |
| 85.27413 d | 14140 | 1.76 | 13.6 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 3, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 10.3σ (26549 and 5006 ppm): an eclipsing binary at 170.5483 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1531 b subtracted; 65,046 points over 1470.42 d, white noise 116 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.46592 d | 80.3 | 3.68 | 6.19 | 16 | candidate |
| 7.48463 d | 37.26 | 1.43 | 5.999 | 161 | candidate (odd/even depths differ by 3.0σ) |
| 2.460338 d | 24.62 | 0.805 | 5.221 | 0 |  (0 transits with data) |
| 0.6799347 d | 18.3 | 0.404 | 5.212 | 0 |  (0 transits with data) |
| 1.293943 d | 8.987 | 3.1 | 5.081 | 1042 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

