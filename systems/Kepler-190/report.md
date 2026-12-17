# Kepler-190

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158789380 | 1 | 2 min | 18,137 | 2460533 to 2460559 |
| Kepler | kplr008616637 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-190 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.09) | — | — | — | — | — | — | — | not run |
| Kepler | 666 | folded (SNR 53.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 712 transits folded at one period: T0 2455693.90981 ± 0.00149, P 2.0200078 ± 0.00000716 d, 282 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-190 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 357 | folded (SNR 40.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 384 transits folded at one period: T0 2455695.62275 ± 0.00123, P 3.7630477 ± 0.000011 d, 312 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-190 b, Kepler-190 c subtracted; 18,061 points over 25.8106 d, white noise 8454 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.19037 d | 8458 | 0.494 | 5.822 | 3 | candidate |
| 6.516886 d | 4701 | 1 | 5.322 | 4 | candidate |
| 1.903191 d | 3142 | 0.577 | 4.869 | 13 | unstable |
| 0.8115332 d | 2265 | 0.426 | 4.647 | 31 | alias |
| 4.250926 d | 3738 | 0.795 | 4.623 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-190 b, Kepler-190 c subtracted; 64,583 points over 1459.45 d, white noise 203.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.52764 d | 223.3 | 2.24 | 7.688 | 16 | threshold (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 13, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (333 and 143 ppm): an eclipsing binary at 169.0553 d?) |
| 77.99151 d | 151.3 | 4.23 | 7.676 | 18 | threshold (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 18, 10.3σ; another planet's transit or a gap's edge?)) |
| 63.04325 d | 159.1 | 3.05 | 7.665 | 23 | candidate (inconsistent depths: χ²/dof 6.5) |
| 6.830958 d | 38.13 | 4.22 | 6.369 | 194 | candidate (inconsistent depths: χ²/dof 2.1) |
| 1.690204 d | 32.76 | 1.12 | 5.823 | 226 | candidate (one transit deviates (epoch 843, -4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

