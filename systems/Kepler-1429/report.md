# Kepler-1429

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279917996 | 2 | 2 min | 29,283 | 2460480 to 2460559 |
| Kepler | kplr011285870 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1429 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.73) | — | — | — | — | — | — | — | not run |
| Kepler | 233 | folded (SNR 10) | — | 0.01079 +0.00055 −0.00062 | 86.83 +0.81 −0.58 | 0.561 +0.078 −0.123 | 10.12 +0.57 −0.53 | 2.851 +0.151 −0.123 | 116 +12 −13 | ok, 221 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455694.58251 ± 0.00261, P 4.4849070 ± 0.0000277 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1429 b folded, Kepler](figures/Kepler-1429_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1429 b subtracted; 29,123 points over 79.3179 d, white noise 18710 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.56771 d | 18930 | 2.85 | 8.482 | 2 | untested (single event: one transit carries 69% of the SNR²) |
| 19.82502 d | 15850 | 1.97 | 6.991 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 13.27473 d | 9237 | 2.67 | 6.897 | 4 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (3905 and 16029 ppm): an eclipsing binary at 26.5495 d?) |
| 11.60287 d | 11300 | 1.44 | 6.754 | 4 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 4.428242 d | 9436 | 0.652 | 6.255 | 10 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1429 b subtracted; 51,328 points over 1459.45 d, white noise 330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.57487 d | 269.4 | 3.4 | 5.73 | 10 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 10, 4.7σ; another planet's transit or a gap's edge?)) |
| 1.103176 d | 78.12 | 0.331 | 5.398 | 0 |  (0 transits with data) |
| 1.789848 d | 56.17 | 0.925 | 5.005 | 0 |  (0 transits with data) |
| 2.69196 d | 63.82 | 1.05 | 4.991 | 54 | candidate |
| 3.042375 d | 57.1 | 1.39 | 4.834 | 285 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

