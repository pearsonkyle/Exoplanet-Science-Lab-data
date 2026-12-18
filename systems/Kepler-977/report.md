# Kepler-977

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159768168 | 2 | 2 min | 36,264 | 2460507 to 2460559 |
| Kepler | kplr006776401 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-977 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | 47 | 10.2 | 0.02911 +0.00042 −0.00045 | 89.87 +0.09 −0.13 | 0.112 +0.105 −0.077 | 47.84 +0.77 −0.92 | 4.368 +0.062 −0.056 | 848 +24 −26 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455701.351346 ± 0.001930, P 26.85344909 ± 1.3e-4 d; χ²ᵣ 4.18, scatter 24.53 min (median error 10.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6120 ± 23400 ms/yr (ΔBIC 3.564).

![O − C of Kepler-977 b](figures/Kepler-977_b_oc.svg)

**Velocities:** no velocities.

![Kepler-977 b folded, Kepler](figures/Kepler-977_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-977 b subtracted; 36,100 points over 52.6537 d, white noise 21970 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.305172 d | 8704 | 0.997 | 5.563 | 9 | candidate |
| 10.61285 d | 10600 | 1.02 | 5.166 | 5 | alias |
| 1.439327 d | 6653 | 0.374 | 5.018 | 35 | candidate |
| 8.094893 d | 9459 | 0.862 | 4.92 | 7 | candidate |
| 4.099269 d | 7440 | 0.816 | 4.901 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-977 b subtracted; 64,559 points over 1459.45 d, white noise 283.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.27601 d | 164.8 | 2.71 | 7.077 | 34 | residue (one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?)) |
| 16.53536 d | 182.3 | 0.855 | 6.659 | 0 |  (0 transits with data) |
| 80.56272 d | 254.6 | 2.01 | 6.631 | 17 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 4.9; odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (78 and 407 ppm): an eclipsing binary at 161.1254 d?) |
| 22.68059 d | 165.4 | 1.21 | 6.31 | 36 | candidate |
| 23.21705 d | 126.4 | 2.1 | 6.261 | 59 | candidate (one transit deviates (epoch 1, 7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

