# Kepler-412

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158170594 | 11 | 2 min | 190,742 | 2458683 to 2460559 |
| Kepler | kplr007877496 | 22 | 29 min, 59 s | 480,730 | 2454965 to 2456424 |

## Kepler-412 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 153 | folded (SNR 53.9) | — | 0.10492 +0.00166 −0.00163 | 80.92 +0.55 −0.51 | 0.782 +0.020 −0.023 | 4.95 +0.17 −0.15 | 2.108 +0.038 −0.041 | 11009 +352 −339 | ok, 152 windows |
| Kepler | 693 | 693 | 0.581 | — | — | — | — | — | — | no posterior, 693 windows |

TESS: too shallow to time transit by transit; all 178 transits folded at one period: T0 2459620.95114 ± 0.00145, P 1.7208614 ± 0.0000046 d, 9790 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 172 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 693 times over 4.0 yr; T0 2455657.807234 ± 0.000017, P 1.72086136 ± 7.0e-8 d; χ²ᵣ 1.253, scatter 0.7612 min (median error 0.581 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 52.76 ± 11.7 ms/yr (ΔBIC -18.9).

![O − C of Kepler-412 b](figures/Kepler-412_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 737 times over 15.31 yr (Kepler 693, TESS 44): dP/dt 2.891 ± 3.98 ms/yr (ΔBIC 6.076). No flag; Q′★ above 9.4e+4 (95%) if the planet raises the tide.

![All published times of Kepler-412 b](figures/Kepler-412_b_baseline.svg)

![Kepler-412 b folded, TESS](figures/Kepler-412_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-412 b subtracted; 189,983 points over 1875.85 d, white noise 11990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.61174 d | 5466 | 3.14 | 6.866 | 4 | candidate |
| 93.78166 d | 8617 | 2.26 | 6.501 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 64.14223 d | 4027 | 2.89 | 6.455 | 6 | candidate |
| 40.80622 d | 3807 | 3.14 | 6.255 | 6 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (1521 and 5384 ppm): an eclipsing binary at 81.6124 d?) |
| 94.87738 d | 5820 | 4.05 | 6.243 | 2 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-412 b subtracted; 479,742 points over 1459.45 d, white noise 233.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 8.60433 d (501.3 ppm, SNR 16.98, 34 transits); 10.32517 d (495.8 ppm, SNR 15.05, 28 transits); 15.48777 d (495.6 ppm, SNR 13.42, 20 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.720861 d | 471.9 | 0.301 | 35.93 | 172 | residue |
| 0.8604308 d | 241.7 | 0.313 | 26.47 | 344 | residue (odd/even depths differ by 23.9σ (466 and 31 ppm): an eclipsing binary at 1.7209 d?) |
| 3.441723 d | 446.9 | 0.313 | 24.01 | 85 | residue |
| 0.5736213 d | 162.6 | 0.311 | 21.76 | 516 | residue |
| 5.162587 d | 472.7 | 0.276 | 19.9 | 58 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

