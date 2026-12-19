# TOI-1937 A

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268301217 | 9 | 30 min, 2 min | 117,548 | 2458492 to 2460747 |

## TOI-1937 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 217 | 211 | 1.86 | 0.13161 +0.00094 −0.00078 | 77.56 +0.16 −0.26 | 0.855 +0.008 −0.004 | 3.96 +0.04 −0.05 | 1.393 +0.016 −0.009 | 17321 +249 −206 | ok, not converged, 211 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 211 times over 6.2 yr; T0 2459858.400727 ± 0.000094, P 0.94667906 ± 1.3e-7 d; χ²ᵣ 0.9452, scatter 2.049 min (median error 1.86 min). No flag.

No period stands out in the O − C.

Period change (not significant): 21.05 ± 12.4 ms/yr (ΔBIC 2.455).

![O − C of TOI-1937 A b](figures/TOI-1937_A_b_oc.svg)

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 3098 m/s, mass < 16.75 M Jup (95%), e held. The catalogue: K 386 m/s, 2.01 M Jup, e 0.

![TOI-1937 A b folded, TESS](figures/TOI-1937_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1937 A b subtracted; 117,059 points over 2255.25 d, white noise 4770 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.31986 d | 19610 | 2.06 | 20.27 | 2 | alias (single event: one transit carries 97% of the SNR²) |
| 73.85589 d | 19610 | 2.06 | 20.27 | 2 | alias (single event: one transit carries 97% of the SNR²) |
| 82.06277 d | 19650 | 2.03 | 19.6 | 2 | alias (single event: one transit carries 97% of the SNR²; odd/even depths differ by 10.6σ (4953 and 19994 ppm): an eclipsing binary at 164.1255 d?) |
| 84.96418 d | 13900 | 2.9 | 19.59 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 17, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 7.9σ (7094 and 17610 ppm): an eclipsing binary at 169.9284 d?) |
| 96.29273 d | 13960 | 2.9 | 19.59 | 2 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 15, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 7.9σ (7097 and 17608 ppm): an eclipsing binary at 192.5855 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

