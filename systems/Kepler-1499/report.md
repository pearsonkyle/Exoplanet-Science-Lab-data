# Kepler-1499

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120105569 | 9 | 30 min, 2 min | 124,728 | 2458683 to 2460533 |
| Kepler | kplr006265665 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1499 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 7.82) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455659.24853 ± 0.00589, P 44.2022399 ± 0.000628 d, 99.3 ppm in the fold.

Kepler fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1499 b folded, Kepler](figures/Kepler-1499_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1499 b subtracted; 124,147 points over 1849.77 d, white noise 5508 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.04274 d | 9557 | 0.63 | 7.643 | 1 |  (1 transit with data) |
| 95.12502 d | 5826 | 2.07 | 7.486 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 69.51444 d | 5791 | 2.07 | 7.47 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 65.31032 d | 2477 | 6.18 | 6.935 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 34.75884 d | 2129 | 4.42 | 6.756 | 4 | candidate (single event: one transit carries 55% of the SNR²; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1157 and 3473 ppm): an eclipsing binary at 69.5177 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1499 b subtracted; 50,398 points over 1437.38 d, white noise 151.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.22375 d | 190.1 | 5.82 | 17.28 | 25 | residue (inconsistent depths: χ²/dof 41.5; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (251 and 137 ppm): an eclipsing binary at 88.4475 d?) |
| 96.99493 d | 216.4 | 8.55 | 12.95 | 8 | threshold (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 63.0; odd/even transits offset by 127.2 min (4.1σ): an eccentric eclipsing binary at 193.9899 d?) |
| 22.112 d | 97.45 | 5.66 | 12.13 | 49 | residue (inconsistent depths: χ²/dof 24.3; odd/even depths differ by 12.2σ; odd/even depths differ by 11.6σ (193 and 6 ppm): an eclipsing binary at 44.2240 d?) |
| 88.36855 d | 212.6 | 5.66 | 11.88 | 10 | residue (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 58.2; odd/even transits offset by 102.7 min (3.8σ): an eccentric eclipsing binary at 176.7371 d?; secondary eclipse at phase 0.194, 58% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 63.12302 d | 161.6 | 5.56 | 11.7 | 17 | candidate (inconsistent depths: χ²/dof 30.6; odd/even transits offset by 76.8 min (5.3σ): an eccentric eclipsing binary at 126.2460 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

