# TIC 206466666

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 206466666 | 5 | 30 min, 10 min, 3 min | 31,183 | 2458386 to 2460988 |

## TIC 206466666 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 9.11) | — | 0.02669 +0.00177 −0.00147 | 89.22 +0.52 −0.45 | 0.347 +0.184 −0.232 | 25.05 +1.35 −1.19 | 2.620 +0.235 −0.171 | 712 +97 −76 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 19 transits folded at one period: T0 2459689.96464 ± 0.0029, P 9.1049328 ± 0.0000352 d, 673 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 862.6 m/s, mass < 7.575 M Jup (95%), e held.

![TIC 206466666 b folded, TESS](figures/TIC_206466666_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 206466666 b subtracted; 30,872 points over 2602.27 d, white noise 975.2 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 214. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.99415 d | 242700 | 0.644 | 664.8 | 3 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 94, 809.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 475.1σ; odd/even depths differ by 405.8σ (71431 and 368369 ppm): an eclipsing binary at 53.9883 d?; secondary eclipse at phase 0.994, 34% of the transit's depth (SNR 317.6): a companion that bright is a star (eclipsing binary)) |
| 41.1063 d | 188500 | 0.722 | 658 | 4 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 415162.5; odd/even depths differ by 309.5σ; odd/even depths differ by 443.3σ (334890 and 78175 ppm): an eclipsing binary at 82.2126 d?) |
| 27.77215 d | 279500 | 1.17 | 648.3 | 2 | threshold (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 93, 172.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 187.8σ; odd/even depths differ by 277.2σ (569850 and 245382 ppm): an eclipsing binary at 55.5443 d?) |
| 20.55318 d | 125400 | 0.712 | 534.6 | 6 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 293843.5; odd/even depths differ by 478.0σ; odd/even depths differ by 390.1σ (193416 and -188 ppm): an eclipsing binary at 41.1064 d?) |
| 13.49944 d | 92080 | 1.36 | 484.1 | 7 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 286155.6; odd/even depths differ by 252.3σ; odd/even depths differ by 191.8σ (68422 and 140055 ppm): an eclipsing binary at 26.9989 d?; secondary eclipse at phase 0.987, 61% of the transit's depth (SNR 370.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

