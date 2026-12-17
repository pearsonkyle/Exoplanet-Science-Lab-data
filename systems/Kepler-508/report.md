# Kepler-508

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271671025 | 10 | 2 min | 182,794 | 2458683 to 2460559 |
| Kepler | kplr007375348 | 19 | 29 min, 59 s | 229,422 | 2454954 to 2456424 |

## Kepler-508 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.61) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | 47 | 10.7 | 0.01164 +0.00017 −0.00017 | 89.20 +0.19 −0.15 | 0.435 +0.065 −0.091 | 31.42 +1.31 −1.22 | 5.624 +0.069 −0.062 | 136 +4 −4 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455662.539278 ± 0.001130, P 25.30888824 ± 6.8e-5 d; χ²ᵣ 1.157, scatter 13.65 min (median error 10.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5624 ± 11700 ms/yr (ΔBIC 3.58).

![O − C of Kepler-508 b](figures/Kepler-508_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-508 b folded, Kepler](figures/Kepler-508_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-508 b subtracted; 182,184 points over 1875.85 d, white noise 2136 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.604548 d | 298.5 | 0.878 | 5.992 | 98 | candidate |
| 37.36074 d | 793.3 | 1.78 | 5.641 | 6 | candidate |
| 61.48681 d | 1011 | 1.95 | 5.213 | 3 | candidate |
| 3.00535 d | 160.4 | 2.46 | 5.051 | 86 | candidate |
| 9.833887 d | 627.7 | 0.568 | 5.029 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-508 b subtracted; 228,809 points over 1470.42 d, white noise 53.17 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Listed: 47.74325 d (77.03 ppm, SNR 13.72, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.74325 d | 77.03 | 2.74 | 13.72 | 22 | threshold |
| 95.48643 d | 82.83 | 2.68 | 10.71 | 12 | alias (secondary eclipse at phase 0.500, 80% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 23.8717 d | 32.51 | 2.66 | 8.616 | 50 | alias (inconsistent depths: χ²/dof 3.3; odd/even depths differ by 10.5σ; odd/even depths differ by 10.0σ (77 and 1 ppm): an eclipsing binary at 47.7434 d?) |
| 9.548903 d | 16.88 | 2.94 | 7.493 | 127 | alias (inconsistent depths: χ²/dof 2.1) |
| 15.91458 d | 20.17 | 3.2 | 7.134 | 75 | alias (inconsistent depths: χ²/dof 2.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

