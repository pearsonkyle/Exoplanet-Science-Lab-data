# Kepler-760

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158494681 | 3 | 2 min | 47,703 | 2460480 to 2460559 |
| Kepler | kplr008222813 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-760 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.37) | — | — | — | — | — | — | — | not run |
| Kepler | 132 | 109 | 9.15 | 0.03148 +0.00055 −0.00058 | 88.46 +0.26 −0.24 | 0.534 +0.057 −0.070 | 19.86 +0.90 −0.85 | 2.953 +0.049 −0.044 | 991 +35 −36 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 109 times over 3.3 yr; T0 2455765.036496 ± 0.000604, P 8.70419469 ± 1.5e-5 d; χ²ᵣ 1.054, scatter 10.77 min (median error 9.15 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4092 ± 3060 ms/yr (ΔBIC 2.802).

![O − C of Kepler-760 b](figures/Kepler-760_b_oc.svg)

**Velocities:** no velocities.

![Kepler-760 b folded, Kepler](figures/Kepler-760_b_kepler_fold.svg)

## Kepler-760 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 462 | folded (SNR 27) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 496 transits folded at one period: T0 2455804.67353 ± 0.00139, P 2.4669663 ± 0.00000959 d, 260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-760 b, Kepler-760 c subtracted; 47,434 points over 79.3178 d, white noise 36890 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.09791 d | 91050 | 0.959 | 10.57 | 1 |  (1 transit with data; odd/even depths differ by 3.3σ (32159 and 91585 ppm): an eclipsing binary at 48.1958 d?) |
| 25.14698 d | 64460 | 1.7 | 9.716 | 1 |  (1 transit with data) |
| 26.26332 d | 64020 | 1.73 | 9.708 | 1 |  (1 transit with data) |
| 17.53596 d | 37310 | 1.64 | 8.488 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, 4.1σ; another planet's transit or a gap's edge?)) |
| 14.28214 d | 18550 | 1.82 | 7.425 | 6 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 4, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.7σ (10536 and 29344 ppm): an eclipsing binary at 28.5643 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-760 b, Kepler-760 c subtracted; 54,752 points over 1238.54 d, white noise 329.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.927194 d | 152 | 0.833 | 5.921 | 0 |  (0 transits with data) |
| 89.08584 d | 249.5 | 2.6 | 5.785 | 14 | candidate |
| 2.139697 d | 79.38 | 0.554 | 5.18 | 0 |  (0 transits with data) |
| 0.9587291 d | 69.67 | 0.302 | 5.058 | 0 |  (0 transits with data) |
| 0.5069738 d | 69.85 | 0.162 | 5.031 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

