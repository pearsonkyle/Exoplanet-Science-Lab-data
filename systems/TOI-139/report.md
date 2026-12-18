# TOI-139

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 62483237 | 5 | 2 min | 73,311 | 2458325 to 2461260 |

## TOI-139 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 8 | 5.09 | 0.03516 +0.00086 −0.00085 | 88.45 +0.15 −0.15 | 0.743 +0.032 −0.040 | 27.31 +1.46 −1.45 | 2.235 +0.064 −0.050 | 1236 +61 −59 | ok, 8 windows |

TESS: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

**All missions on one line:** 8 times over 7.9 yr; T0 2459376.279347 ± 0.309000, P 11.08151047 ± 3.2e-3 d; χ²ᵣ 57740, scatter 1631 min (median error 5.09 min). Flags: excess scatter.

Period change (not significant): 135300 ± 321000 ms/yr (ΔBIC -10290).

![O − C of TOI-139 b](figures/TOI-139_b_oc.svg)

**Transits and velocities in one fit** (10 velocities: HARPS pre-2015, 10; left out as too coarse for this planet: Gaia RVS, HARPS post-2015): the amplitude is not measured: K < 4.575 m/s, mass < 0.04058 M Jup (95%), e held.

![TOI-139 b folded, TESS](figures/TOI-139_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-139 b subtracted; 59,036 points over 2925.71 d, white noise 772.3 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 9.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.23855 d | 1997 | 7.57 | 18.09 | 3 | alias (single event: one transit carries 73% of the SNR²; odd/even depths differ by 11.6σ (386 and 2141 ppm): an eclipsing binary at 56.4771 d?) |
| 51.09446 d | 2461 | 3.86 | 16.58 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 48.77182 d | 2437 | 3.85 | 16.55 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 42.9192 d | 2434 | 3.85 | 16.55 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 38.32071 d | 2432 | 3.85 | 16.55 | 2 | alias (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

