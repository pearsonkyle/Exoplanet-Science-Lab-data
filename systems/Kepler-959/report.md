# Kepler-959

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137411481 | 9 | 30 min, 10 min, 2 min | 89,014 | 2458683 to 2460559 |
| Kepler | kplr005621125 | 19 | 29 min, 59 s | 164,211 | 2454954 to 2456424 |

## Kepler-959 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 15.3) | — | 0.02068 +0.00073 −0.00081 | 88.76 +0.56 −0.44 | 0.396 +0.115 −0.171 | 18.21 +0.89 −1.02 | 5.842 +0.168 −0.167 | 428 +31 −33 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455691.06000 ± 0.00425, P 14.8006667 ± 0.000148 d, 425 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-959 b folded, Kepler](figures/Kepler-959_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-959 b subtracted; 88,563 points over 1875.84 d, white noise 2271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.66315 d | 279600 | 0.476 | 150.5 | 0 | residue (0 transits with data) |
| 67.04581 d | 118300 | 0.476 | 98.23 | 0 | residue (0 transits with data) |
| 74.22055 d | 92810 | 0.476 | 88.24 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 102.5σ; another planet's transit or a gap's edge?)) |
| 80.68073 d | 92280 | 0.476 | 88.01 | 1 | residue (1 transit with data; odd/even depths differ by 124.7σ (283802 and 3223 ppm): an eclipsing binary at 161.3615 d?) |
| 78.76537 d | 91440 | 0.476 | 87.32 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 102.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 124.5σ; odd/even depths differ by 125.0σ (283256 and 2164 ppm): an eclipsing binary at 157.5307 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-959 b subtracted; 163,527 points over 1470.42 d, white noise 101.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9809258 d | 181 | 10.9 | 32.49 | 1301 | threshold |
| 1.961909 d | 189.2 | 10 | 22.98 | 653 | alias (secondary eclipse at phase 0.460, 90% of the transit's depth (SNR 20.6): a companion that bright is a star (eclipsing binary)) |
| 2.942824 d | 188.4 | 10.4 | 19.01 | 433 | alias (secondary eclipse at phase 0.661, 99% of the transit's depth (SNR 18.8): a companion that bright is a star (eclipsing binary)) |
| 3.923927 d | 188.8 | 9.81 | 16.16 | 328 | alias (secondary eclipse at phase 0.503, 103% of the transit's depth (SNR 16.4): a companion that bright is a star (eclipsing binary)) |
| 4.904892 d | 193.5 | 10.2 | 15.04 | 258 | threshold (secondary eclipse at phase 0.794, 94% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

