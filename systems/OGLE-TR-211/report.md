# OGLE-TR-211

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 390001646 | 5 | 2 min | 89,547 | 2458570 to 2460775 |

## OGLE-TR-211 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | folded (SNR 7.26) | — | 0.16001 +0.00957 −0.00968 | 88.44 +1.05 −1.47 | 0.162 +0.151 −0.109 | 5.90 +0.40 −0.36 | 5.451 +0.368 −0.348 | 25603 +3153 −3005 | ok, 34 windows |

TESS: too shallow to time transit by transit; all 39 transits folded at one period: T0 2459672.40022 ± 0.00592, P 3.6772640 ± 0.0000342 d, 24000 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (19 velocities: FLAMES · Udalski 2008, 19): the amplitude is not measured: K < 150.3 m/s, mass < 1.186 M Jup (95%), e 0.413 +0.259 −0.227 (consistent with zero: under 0.793 at 95%). The catalogue: K 82 m/s, 1.03 M Jup, e 0.

![OGLE-TR-211 b folded, TESS](figures/OGLE-TR-211_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-211 b subtracted; 89,233 points over 2204.58 d, white noise 61950 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 8.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8312008 d | 24710 | 8.17 | 19.8 | 155 | candidate (inconsistent depths: χ²/dof 4.6) |
| 1.660524 d | 26170 | 7.54 | 14.4 | 77 | alias (inconsistent depths: χ²/dof 4.2; secondary eclipse at phase 0.473, 92% of the transit's depth (SNR 13.1): a companion that bright is a star (eclipsing binary)) |
| 1.152595 d | 16700 | 11.2 | 13.26 | 112 | candidate (inconsistent depths: χ²/dof 3.2) |
| 2.487954 d | 26700 | 8.24 | 12.45 | 52 | alias (inconsistent depths: χ²/dof 4.7; secondary eclipse at phase 0.667, 89% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 3.324838 d | 30620 | 7.98 | 12.35 | 40 | alias (inconsistent depths: χ²/dof 6.0; secondary eclipse at phase 0.250, 91% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

