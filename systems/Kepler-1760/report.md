# Kepler-1760

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48421060 | 9 | 2 min | 147,862 | 2459391 to 2460559 |
| Kepler | kplr011177543 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1760 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 12.7) | — | 0.02175 +0.00145 −0.00119 | 88.94 +0.10 −0.10 | 0.913 +0.016 −0.022 | 49.49 +4.22 −3.56 | 2.717 +0.157 −0.149 | 473 +65 −50 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455703.27964 ± 0.00218, P 38.3263313 ± 0.000198 d, 304 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1760 b folded, Kepler](figures/Kepler-1760_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1760 b subtracted; 147,153 points over 1168.55 d, white noise 10120 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.7697 d | 4269 | 3.19 | 6.146 | 3 | candidate |
| 78.21371 d | 4190 | 2.94 | 5.997 | 3 | candidate |
| 87.43995 d | 4270 | 2.69 | 5.98 | 3 | candidate |
| 5.627041 d | 1627 | 1.54 | 5.947 | 37 | candidate |
| 6.222943 d | 1369 | 2.15 | 5.562 | 33 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1760 b subtracted; 51,332 points over 1459.45 d, white noise 242 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.36063 d | 187.9 | 4.05 | 6.972 | 12 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 12, 7.5σ; another planet's transit or a gap's edge?)) |
| 55.36436 d | 168.6 | 3.08 | 6.741 | 19 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 17, 7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (241 and 83 ppm): an eclipsing binary at 110.7287 d?) |
| 65.21632 d | 215 | 2.32 | 6.675 | 16 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 14, 5.9σ; another planet's transit or a gap's edge?)) |
| 10.04842 d | 127.9 | 0.803 | 6.031 | 0 |  (0 transits with data) |
| 58.02018 d | 172.7 | 2.84 | 5.978 | 17 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 16, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (110 and 282 ppm): an eclipsing binary at 116.0404 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

