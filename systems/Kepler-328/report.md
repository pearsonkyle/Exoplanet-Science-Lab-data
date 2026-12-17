# Kepler-328

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184164097 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr004939346 | 13 | 29 min | 50,193 | 2455003 to 2456424 |

## Kepler-328 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 27.9 | 0.27747 +0.15066 −0.15592 | 85.49 +1.43 −1.45 | 2.356 +0.799 −0.680 | 30.23 +2.99 −2.51 | 0.000 +0.000 −0.000 | 76990 +106308 −62216 | ok, 2 windows |
| Kepler | 30 | folded (SNR 9.52) | — | 0.01766 +0.00120 −0.00124 | 88.88 +0.49 −0.32 | 0.603 +0.117 −0.223 | 30.71 +3.41 −2.77 | 7.022 +0.664 −0.448 | 312 +44 −42 | ok, 30 windows |

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455723.92478 ± 0.00746, P 34.9173933 ± 0.000635 d, 299 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

**Velocities:** no velocities.

![Kepler-328 b folded, TESS](figures/Kepler-328_b_tess_fold.svg)

![Kepler-328 b folded, Kepler](figures/Kepler-328_b_kepler_fold.svg)

## Kepler-328 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.18) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 11 | 8.29 | 0.04509 +0.00091 −0.00110 | 89.22 +0.19 −0.15 | 0.663 +0.065 −0.110 | 48.69 +5.45 −4.03 | 9.033 +0.164 −0.163 | 2033 +83 −98 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 2.7 yr; T0 2455535.886080 ± 0.002960, P 71.31190879 ± 6.6e-4 d; χ²ᵣ 2.917, scatter 13.87 min (median error 8.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): 372000 ± 149000 ms/yr (ΔBIC -15.75).

![O − C of Kepler-328 c](figures/Kepler-328_c_oc.svg)

**Velocities:** no velocities.

![Kepler-328 c folded, Kepler](figures/Kepler-328_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-328 b, Kepler-328 c subtracted; 36,399 points over 52.6538 d, white noise 59970 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5888477 d | 12210 | 5.36 | 10.54 | 87 | candidate (inconsistent depths: χ²/dof 2.8) |
| 7.135736 d | 30010 | 8.24 | 9.354 | 7 | candidate (one transit deviates (epoch 0, -3.1σ; another planet's transit or a gap's edge?)) |
| 3.558328 d | 20420 | 7.1 | 8.898 | 15 | candidate (inconsistent depths: χ²/dof 4.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (29788 and 14229 ppm): an eclipsing binary at 7.1167 d?) |
| 0.570728 d | 9160 | 5.52 | 8.219 | 90 | candidate (inconsistent depths: χ²/dof 3.7) |
| 1.77163 d | 14390 | 6.14 | 8.113 | 29 | alias (inconsistent depths: χ²/dof 3.3; odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (21270 and 8215 ppm): an eclipsing binary at 3.5433 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-328 b, Kepler-328 c subtracted; 50,012 points over 1421.19 d, white noise 565.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.29594 d | 319.3 | 1.16 | 5.883 | 25 | alias |
| 0.5897146 d | 40.33 | 2.42 | 5.828 | 1755 | alias |
| 25.85972 d | 351.9 | 1.25 | 5.63 | 23 | candidate |
| 1.179468 d | 56.67 | 2.28 | 5.625 | 880 | alias |
| 26.1695 d | 235.1 | 2.73 | 5.582 | 41 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

