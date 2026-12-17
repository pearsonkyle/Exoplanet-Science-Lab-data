# Kepler-666

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267989336 | 4 | 2 min | 66,989 | 2460368 to 2460584 |
| Kepler | kplr011153539 | 13 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-666 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 7.04) | — | — | — | — | — | — | — | not run |
| Kepler | 231 | folded (SNR 23.4) | — | 0.01903 +0.00048 −0.00046 | 88.86 +0.76 −1.02 | 0.182 +0.154 −0.121 | 9.08 +0.24 −0.33 | 3.783 +0.064 −0.079 | 362 +18 −17 | ok, 227 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 251 transits folded at one period: T0 2455715.15547 ± 0.00327, P 4.4987862 ± 0.0000358 d, 346 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-666 b folded, Kepler](figures/Kepler-666_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-666 b subtracted; 66,662 points over 216.641 d, white noise 32890 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5617666 d | 6397 | 3.02 | 13.48 | 171 | threshold |
| 1.123619 d | 7052 | 3.29 | 11.15 | 87 | residue (secondary eclipse at phase 0.508, 70% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 0.8426404 d | 5803 | 2.61 | 9.156 | 112 | threshold (secondary eclipse at phase 0.666, 83% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 1.685269 d | 6816 | 3.27 | 8.723 | 57 | alias (secondary eclipse at phase 0.337, 92% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 2.247128 d | 6861 | 3.59 | 8.14 | 43 | alias (secondary eclipse at phase 0.499, 95% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-666 b subtracted; 51,588 points over 1459.45 d, white noise 528.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.9327 d | 527 | 2.31 | 5.537 | 8 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?)) |
| 85.7011 d | 493.7 | 1.63 | 5.241 | 12 | candidate (single event: one transit carries 67% of the SNR²) |
| 84.22175 d | 507.4 | 1.23 | 4.777 | 6 | alias (single event: one transit carries 64% of the SNR²) |
| 76.38572 d | 424.1 | 1.42 | 4.709 | 11 | candidate |
| 74.01921 d | 326 | 2.16 | 4.575 | 16 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

