# LTT 9779

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 183985250 | 5 | 2 min | 76,680 | 2458354 to 2461260 |

## LTT 9779 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 136 | 132 | 1.63 | 0.04481 +0.00085 −0.00084 | 75.97 +0.43 −0.40 | 0.920 +0.006 −0.007 | 3.80 +0.09 −0.09 | 0.815 +0.010 −0.010 | 2008 +77 −75 | ok, not converged, 132 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 132 times over 8.0 yr; T0 2459837.750925 ± 0.000099, P 0.79206402 ± 7.1e-8 d; χ²ᵣ 0.9931, scatter 1.677 min (median error 1.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): -8.217 ± 6.37 ms/yr (ΔBIC 3.221).

![O − C of LTT 9779 b](figures/LTT_9779_b_oc.svg)

**Velocities:** no posterior.

![LTT 9779 b folded, TESS](figures/LTT_9779_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LTT 9779 b subtracted; 76,180 points over 2906.2 d, white noise 621.1 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.18017 d | 296.9 | 2.59 | 6.239 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 39.06728 d | 428.5 | 1.02 | 5.816 | 3 | candidate |
| 3.462218 d | 226.1 | 0.317 | 5.557 | 33 | candidate |
| 2.323883 d | 118.8 | 0.732 | 5.362 | 48 | candidate |
| 1.06159 d | 52.39 | 1.5 | 4.955 | 103 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

