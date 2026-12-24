# Kepler-1744

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159575346 | 2 | 2 min | 35,568 | 2460507 to 2460559 |
| Kepler | kplr006946199 | 14 | 29 min, 59 s | 88,899 | 2455185 to 2456424 |

## Kepler-1744 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 26 | 8.35 | 0.03517 +0.00064 −0.00066 | 89.27 +0.16 −0.13 | 0.560 +0.065 −0.096 | 44.22 +2.93 −2.44 | 5.582 +0.084 −0.078 | 1237 +45 −46 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 26 times over 2.9 yr; T0 2455722.896813 ± 0.001180, P 37.10106170 ± 1.3e-4 d; χ²ᵣ 1.027, scatter 8.79 min (median error 8.35 min). No flag.

No period stands out in the O − C.

Period change (not significant): 31270 ± 29900 ms/yr (ΔBIC 2.136).

![O − C of Kepler-1744 b](figures/Kepler-1744_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1744 b folded, Kepler](figures/Kepler-1744_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1744 b subtracted; 35,398 points over 52.6509 d, white noise 30790 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.13278 d | 21360 | 1.45 | 5.55 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 24.32847 d | 22290 | 1.3 | 5.513 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 2.038968 d | 9636 | 0.51 | 5.501 | 26 | candidate |
| 13.45844 d | 16840 | 2.29 | 5.454 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 11.0111 d | 15980 | 1.13 | 5.295 | 4 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1744 b subtracted; 88,558 points over 1238.55 d, white noise 369.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Listed: 52.40978 d (1814 ppm, SNR 52.89, 21 transits); 14.97495 d (544.5 ppm, SNR 29.18, 73 transits); 9.52923 d (330.1 ppm, SNR 22.63, 110 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.40978 d | 1814 | 3.55 | 52.89 | 21 | threshold (inconsistent depths: χ²/dof 134.7; odd/even depths differ by 51.7σ; odd/even depths differ by 52.1σ (-10 and 3538 ppm): an eclipsing binary at 104.8196 d?) |
| 34.94017 d | 1194 | 3.5 | 43.08 | 32 | unstable (inconsistent depths: χ²/dof 116.6; odd/even transits offset by 8.6 min (4.1σ): an eccentric eclipsing binary at 69.8803 d?) |
| 26.20512 d | 964.2 | 3.18 | 37.54 | 41 | alias (inconsistent depths: χ²/dof 99.1; odd/even depths differ by 36.5σ; odd/even depths differ by 36.5σ (22 and 1899 ppm): an eclipsing binary at 52.4102 d?) |
| 20.96397 d | 696.1 | 3.48 | 32.73 | 55 | alias (inconsistent depths: χ²/dof 81.9; odd/even transits offset by -10.6 min (3.5σ): an eccentric eclipsing binary at 41.9279 d?) |
| 17.47019 d | 609.9 | 3.56 | 30.99 | 62 | alias (inconsistent depths: χ²/dof 74.9; odd/even depths differ by 29.9σ; odd/even depths differ by 29.5σ (1184 and 23 ppm): an eclipsing binary at 34.9404 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
