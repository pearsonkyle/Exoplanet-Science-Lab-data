# Kepler-1500

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121786521 | 4 | 2 min | 69,865 | 2460313 to 2460533 |
| Kepler | kplr004645174 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1500 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 9.55) | — | 0.00952 +0.00053 −0.00052 | 89.07 +0.60 −0.49 | 0.311 +0.151 −0.201 | 19.11 +0.90 −0.78 | 5.707 +0.289 −0.304 | 91 +10 −10 | ok, not converged, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455701.52525 ± 0.00591, P 15.0330105 ± 0.000211 d, 86.7 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1500 b folded, Kepler](figures/Kepler-1500_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1500 b subtracted; 69,476 points over 220.276 d, white noise 16860 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.00861 d | 13970 | 1.61 | 6.336 | 2 | untested (single event: one transit carries 59% of the SNR²) |
| 13.12319 d | 9088 | 1 | 6.208 | 7 | alias (single event: one transit carries 51% of the SNR²) |
| 20.39392 d | 8720 | 1.94 | 6.175 | 4 | candidate (single event: one transit carries 69% of the SNR²) |
| 5.910354 d | 4210 | 1.94 | 6 | 16 | candidate |
| 3.277854 d | 2543 | 2.77 | 5.941 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1500 b subtracted; 64,575 points over 1459.45 d, white noise 252.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Listed: 34.7503 d (180.2 ppm, SNR 10.38, 39 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.7503 d | 180.2 | 3.5 | 10.38 | 39 | threshold |
| 69.49846 d | 230.2 | 2.41 | 7.776 | 20 | alias |
| 17.37512 d | 92.21 | 3.14 | 7.174 | 79 | alias (one transit deviates (epoch 74, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (189 and 4 ppm): an eclipsing binary at 34.7502 d?) |
| 11.58289 d | 71.47 | 2.23 | 5.653 | 115 | alias (inconsistent depths: χ²/dof 1.6) |
| 71.41527 d | 144.7 | 3.22 | 5.509 | 18 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

