# Kepler-617

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164557035 | 10 | 2 min | 168,124 | 2459391 to 2460559 |
| Kepler | kplr010388286 | 26 | 29 min, 59 s | 669,789 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 11.32 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 13.9 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-617 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 143 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| Kepler | 745 | folded (SNR 78) | — | 0.02432 +0.00043 −0.00043 | 87.68 +1.03 −0.77 | 0.359 +0.097 −0.152 | 8.86 +0.39 −0.38 | 1.391 +0.023 −0.015 | 591 +21 −21 | ok, 369 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 812 transits folded at one period: T0 2455695.04108 ± 0.00126, P 1.6826930 ± 0.00000502 d, 597 ppm in the fold.

Kepler fit: 369 of 738 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 15380 m/s, mass < 62.35 M Jup (95%), e held.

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

**TESS + Kepler:** Kepler-617 b subtracted; 835,762 points over 5594.69 d, white noise 404.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.45016 d | 433 | 2.11 | 9.203 | 17 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 8.4; odd/even depths differ by 6.4σ; odd/even depths differ by 6.1σ (707 and 134 ppm): an eclipsing binary at 184.9003 d?) |
| 96.83387 d | 551.7 | 1.15 | 8.477 | 6 | candidate (inconsistent depths: χ²/dof 9.4; odd/even depths differ by 3.5σ (768 and 308 ppm): an eclipsing binary at 193.6677 d?) |
| 80.1334 d | 506.6 | 1.18 | 8.107 | 12 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 10, 5.1σ; another planet's transit or a gap's edge?)) |
| 72.73743 d | 460 | 1.08 | 8.101 | 12 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 11.8) |
| 14.53311 d | 240.1 | 0.785 | 7.972 | 44 | alias (one transit deviates (epoch 60, 8.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

