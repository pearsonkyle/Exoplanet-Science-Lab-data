# Kepler-1600

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003645438 | 14 | 29 min | 54,968 | 2455185 to 2456424 |

## Kepler-1600 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 14.9 | 0.03349 +0.00133 −0.00156 | 89.93 +0.04 −0.03 | 0.335 +0.132 −0.183 | 259.69 +10.95 −12.05 | 11.046 +0.346 −0.291 | 1122 +91 −102 | ok, 3 windows |

**All missions on one line:** 3 times over 2.1 yr; T0 2455672.245528 ± 0.006110, P 386.37173073 ± 7.2e-3 d; χ²ᵣ 0.09141, scatter 2.812 min (median error 14.9 min). No flag.

![O − C of Kepler-1600 b](figures/Kepler-1600_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1600 b folded, Kepler](figures/Kepler-1600_b_kepler_fold.svg)

## Kepler-1600 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 157 | folded (SNR 11.7) | — | 0.01687 +0.00082 −0.00076 | 89.25 +0.52 −0.55 | 0.236 +0.162 −0.163 | 18.02 +0.79 −0.70 | 3.021 +0.136 −0.140 | 285 +28 −25 | ok, 156 windows |

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455802.84690 ± 0.00262, P 7.2981304 ± 0.0000535 d, 297 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1600 c folded, Kepler](figures/Kepler-1600_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1600 b, Kepler-1600 c subtracted; 54,805 points over 1238.54 d, white noise 659 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.37028 d | 315 | 2.03 | 6.657 | 65 | candidate |
| 34.73918 d | 291.6 | 3.71 | 5.903 | 33 | alias |
| 29.17465 d | 290.5 | 2.84 | 5.699 | 40 | residue |
| 8.685356 d | 194.4 | 1.75 | 5.387 | 127 | alias (odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (337 and 55 ppm): an eclipsing binary at 17.3707 d?) |
| 0.8095282 d | 154 | 0.257 | 5.303 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

