# Kepler-289

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007303287 | 24 | 29 min, 59 s | 633,040 | 2454965 to 2456424 |

## Kepler-289 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 31 | folded (SNR 13.8) | — | 0.02047 +0.00095 −0.00087 | 88.95 +0.04 −0.04 | 0.839 +0.019 −0.020 | 45.80 +1.03 −0.97 | 3.345 +0.145 −0.142 | 419 +40 −35 | ok, 32 windows |

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455691.10934 ± 0.00261, P 34.5440334 ± 0.000214 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-289 b folded, Kepler](figures/Kepler-289_b_kepler_fold.svg)

## Kepler-289 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 1.85 | 0.10333 +0.00063 −0.00064 | 89.76 +0.02 −0.02 | 0.440 +0.033 −0.033 | 106.97 +1.71 −1.71 | 9.092 +0.035 −0.039 | 10676 +130 −131 | ok, 9 windows |

**All missions on one line:** 9 times over 3.4 yr; T0 2456076.582348 ± 0.002180, P 125.86475103 ± 7.7e-4 d; χ²ᵣ 45.55, scatter 12.94 min (median error 1.85 min). Flags: excess scatter.

Period change (not significant): -346800 ± 154000 ms/yr (ΔBIC -230.2).

![O − C of Kepler-289 c](figures/Kepler-289_c_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 11 times over 14.47 yr (Kepler 9, TESS 2): dP/dt -8284 ± 19500 ms/yr (ΔBIC 2.217). No flag.

![All published times of Kepler-289 c](figures/Kepler-289_c_baseline.svg)

![Kepler-289 c folded, Kepler](figures/Kepler-289_c_kepler_fold.svg)

## Kepler-289 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 15 | not recovered (fold SNR 5.82) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.82; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-289 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | not recovered (fold SNR 5.32) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.32; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-289 b, Kepler-289 c, Kepler-289 d, Kepler-289 e subtracted; 630,943 points over 1459.46 d, white noise 193.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.04002 d | 330.6 | 7.51 | 12.12 | 20 | unstable (inconsistent depths: χ²/dof 25.5; odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (533 and 133 ppm): an eclipsing binary at 126.0800 d?) |
| 75.55035 d | 476 | 2.21 | 11.56 | 15 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 26.6; odd/even depths differ by 5.7σ; odd/even depths differ by 5.6σ (729 and 269 ppm): an eclipsing binary at 151.1007 d?) |
| 91.90448 d | 442.3 | 6.6 | 11.45 | 10 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 41.2; odd/even depths differ by 11.2σ; odd/even depths differ by 11.2σ (31 and 899 ppm): an eclipsing binary at 183.8090 d?) |
| 31.5223 d | 234.8 | 3.91 | 10.7 | 39 | alias (inconsistent depths: χ²/dof 16.2; odd/even depths differ by 9.7σ; odd/even depths differ by 9.5σ (447 and 29 ppm): an eclipsing binary at 63.0446 d?) |
| 34.56271 d | 220.2 | 7.55 | 10.57 | 33 | residue (inconsistent depths: χ²/dof 12.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

