# Kepler-435

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63211674 | 9 | 30 min, 2 min | 149,722 | 2458711 to 2460559 |
| Kepler | kplr007529266 | 21 | 29 min, 59 s | 395,045 | 2454965 to 2456424 |

## Kepler-435 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 20.3) | — | 0.05742 +0.00155 −0.00144 | 89.43 +0.42 −0.57 | 0.079 +0.077 −0.058 | 7.92 +0.15 −0.16 | 8.762 +0.158 −0.166 | 3297 +180 −164 | ok, 27 windows |
| Kepler | 138 | 137 | 1.29 | — | — | — | — | — | — | no posterior, 137 windows |

TESS: too shallow to time transit by transit; all 33 transits folded at one period: T0 2459637.52937 ± 0.00762, P 8.6001531 ± 0.000123 d, 3080 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 137 times over 4.0 yr; T0 2455724.455103 ± 0.000082, P 8.60015481 ± 1.7e-6 d; χ²ᵣ 1.208, scatter 2.767 min (median error 1.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): 218.6 ± 277 ms/yr (ΔBIC 4.169).

![O − C of Kepler-435 b](figures/Kepler-435_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 150 times over 15.26 yr (Kepler 137, TESS 13): dP/dt 135 ± 108 ms/yr (ΔBIC 3.459). No flag.

![All published times of Kepler-435 b](figures/Kepler-435_b_baseline.svg)

![Kepler-435 b folded, TESS](figures/Kepler-435_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-435 b subtracted; 149,163 points over 1847.82 d, white noise 8000 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.9353 d | 3630 | 5.35 | 6.721 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 78.58908 d | 1785 | 19 | 6.612 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 20, 3.3σ; another planet's transit or a gap's edge?)) |
| 38.47245 d | 2263 | 8.87 | 6.609 | 4 | alias (single event: one transit carries 69% of the SNR²) |
| 77.78044 d | 1660 | 17.4 | 6.346 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 20, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 34.39446 d | 1353 | 12.3 | 5.747 | 6 | residue (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-435 b subtracted; 393,577 points over 1459.45 d, white noise 159.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Listed: 51.74256 d (97.17 ppm, SNR 10.23, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.799669 d | 11.44 | 35.1 | 20.08 | 1539 | alias (inconsistent depths: χ²/dof 1.5; secondary eclipse at phase 0.450, 90% of the transit's depth (SNR 18.1): a companion that bright is a star (eclipsing binary)) |
| 1.125235 d | 11.95 | 25.4 | 15.03 | 1087 | alias (inconsistent depths: χ²/dof 1.5; secondary eclipse at phase 0.450, 85% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 8.598361 d | 41.14 | 12.2 | 12.9 | 137 | residue (inconsistent depths: χ²/dof 3.2) |
| 2.865856 d | 13.2 | 37.3 | 12.61 | 432 | residue (inconsistent depths: χ²/dof 1.4; secondary eclipse at phase 0.450, 70% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 4.299371 d | 21.82 | 16.7 | 11.37 | 280 | residue (inconsistent depths: χ²/dof 2.6; odd/even depths differ by 6.6σ; odd/even depths differ by 6.2σ (11 and 35 ppm): an eclipsing binary at 8.5987 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

