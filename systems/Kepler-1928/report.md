# Kepler-1928

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122450696 | 8 | 30 min, 2 min, 10 min | 98,883 | 2458683 to 2460533 |
| Kepler | kplr003440118 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1928 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 7.56) | — | 0.01945 +0.00302 −0.00294 | 88.47 +0.11 −0.09 | 0.903 +0.034 −0.045 | 33.70 +1.19 −1.11 | 2.105 +0.303 −0.288 | 378 +126 −106 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 75 transits folded at one period: T0 2455689.10099 ± 0.00168, P 19.5778148 ± 0.0000797 d, 320 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1928 b folded, Kepler](figures/Kepler-1928_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1928 b subtracted; 98,435 points over 1849.75 d, white noise 3494 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.879578 d | 854 | 5.21 | 11.01 | 68 | threshold (inconsistent depths: χ²/dof 1.9) |
| 1.439901 d | 605.3 | 3.71 | 9.934 | 135 | alias (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 6.4σ; odd/even depths differ by 6.3σ (227 and 997 ppm): an eclipsing binary at 2.8798 d?) |
| 0.7199598 d | 420.5 | 2.86 | 8.819 | 270 | alias (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (682 and 168 ppm): an eclipsing binary at 1.4399 d?) |
| 5.759251 d | 964.9 | 4.92 | 8.492 | 32 | alias (one transit deviates (epoch 128, 3.3σ; another planet's transit or a gap's edge?)) |
| 8.639192 d | 1189 | 4.03 | 7.836 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1928 b subtracted; 64,906 points over 1470.42 d, white noise 100.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.333604 d | 106.8 | 16.8 | 12.13 | 590 | threshold (inconsistent depths: χ²/dof 2.2; odd/even transits offset by 323.9 min (3.4σ): an eccentric eclipsing binary at 4.6672 d?) |
| 4.685639 d | 129.7 | 12.7 | 9.262 | 302 | threshold (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.169, 81% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 7.001259 d | 142.4 | 14.5 | 8.793 | 198 | alias (inconsistent depths: χ²/dof 2.1) |
| 4.742567 d | 121.7 | 12.7 | 8.491 | 286 | candidate (inconsistent depths: χ²/dof 1.6) |
| 84.52677 d | 759.5 | 3.58 | 8.042 | 12 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 16.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

