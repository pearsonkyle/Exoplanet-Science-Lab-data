# Kepler-617

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164557035 | 10 | 2 min | 168,124 | 2459391 to 2460559 |
| Kepler | kplr010388286 | 26 | 29 min, 59 s | 669,789 | 2454965 to 2456424 |

## Kepler-617 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 143 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| Kepler | 745 | folded (SNR 77.6) | — | 0.02491 +0.00047 −0.00047 | 87.68 +1.00 −0.77 | 0.360 +0.097 −0.148 | 8.86 +0.39 −0.39 | 1.396 +0.016 −0.015 | 621 +24 −23 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 801 transits folded at one period: T0 2455695.04108 ± 0.00126, P 1.6826930 ± 0.00000502 d, 597 ppm in the fold.

Kepler fit: 129 of 258 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-617 b folded, Kepler](figures/Kepler-617_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-617 b subtracted; 167,383 points over 1168.55 d, white noise 11580 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.66173 d | 4156 | 3.02 | 6.352 | 4 | candidate |
| 61.93969 d | 8345 | 1.68 | 5.803 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 11.8214 d | 4359 | 0.435 | 5.347 | 20 | candidate |
| 5.122298 d | 2505 | 0.556 | 5.281 | 47 | candidate |
| 1.03097 d | 1488 | 0.3 | 5.169 | 228 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-617 b subtracted; 668,081 points over 1459.45 d, white noise 342.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.95354 d | 389.9 | 2.69 | 9 | 12 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 9.6; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (514 and 226 ppm): an eclipsing binary at 185.9071 d?) |
| 73.86094 d | 396.3 | 1.66 | 8.743 | 17 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 7.4) |
| 96.83375 d | 554.1 | 1.16 | 8.502 | 6 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 12.4; odd/even depths differ by 4.3σ; odd/even depths differ by 3.6σ (773 and 305 ppm): an eclipsing binary at 193.6675 d?) |
| 14.53312 d | 246.2 | 0.724 | 7.892 | 30 | candidate (one transit deviates (epoch 60, 8.0σ; another planet's transit or a gap's edge?)) |
| 3.284851 d | 91.47 | 1.18 | 7.834 | 228 | threshold (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

