# Kepler-14

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010264660 | 39 | 29 min, 59 s | 1,394,819 | 2454954 to 2456424 |

## Kepler-14 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 188 | 187 | 0.867 | 0.04538 +0.00012 −0.00015 | 85.52 +0.18 −0.14 | 0.582 +0.012 −0.016 | 7.46 +0.10 −0.07 | 6.068 +0.008 −0.009 | 2060 +11 −13 | ok, 94 windows |

Kepler fit: Short cadence binned to 300 s in 141 windows (the model integrates over the longer exposure).

Kepler fit: 94 of 187 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 187 times over 4.0 yr; T0 2455663.680593 ± 0.000056, P 6.79012154 ± 1.1e-6 d; χ²ᵣ 1.553, scatter 1.232 min (median error 0.867 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -34.07 ± 181 ms/yr (ΔBIC 5.176).

![O − C of Kepler-14 b](figures/Kepler-14_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 228 times over 15.32 yr (Kepler 187, TESS 41): dP/dt 31.56 ± 32.8 ms/yr (ΔBIC 4.501). No flag.

![All published times of Kepler-14 b](figures/Kepler-14_b_baseline.svg)

![Kepler-14 b folded, Kepler](figures/Kepler-14_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-14 b subtracted; 1,390,498 points over 1470.42 d, white noise 321.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.16175 d | 80.24 | 13.4 | 6.182 | 17 | alias |
| 61.47026 d | 60.95 | 17 | 6.036 | 23 | candidate |
| 36.32726 d | 52.37 | 13.8 | 5.999 | 38 | alias |
| 18.14954 d | 39.93 | 12.3 | 5.816 | 69 | alias |
| 13.57999 d | 30.43 | 14 | 5.633 | 95 | residue (inconsistent depths: χ²/dof 2.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

