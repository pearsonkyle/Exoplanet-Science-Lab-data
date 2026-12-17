# Kepler-809

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299156496 | 3 | 2 min | 46,169 | 2460480 to 2460559 |
| Kepler | kplr010724369 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-809 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.44) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | 25 | 12.4 | 0.02668 +0.00043 −0.00043 | 89.83 +0.12 −0.14 | 0.186 +0.139 −0.123 | 60.85 +1.28 −2.06 | 7.032 +0.092 −0.085 | 712 +23 −23 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.44; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 25 times over 4.0 yr; T0 2455632.579417 ± 0.002710, P 55.63917685 ± 3.5e-4 d; χ²ᵣ 2.968, scatter 27.94 min (median error 12.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 164200 ± 62300 ms/yr (ΔBIC -17.39).

![O − C of Kepler-809 b](figures/Kepler-809_b_oc.svg)

**Velocities:** no velocities.

![Kepler-809 b folded, Kepler](figures/Kepler-809_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-809 b subtracted; 45,902 points over 79.3181 d, white noise 16550 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.37997 d | 16870 | 0.956 | 6.894 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 32.89326 d | 18550 | 0.777 | 6.828 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 25.28986 d | 17160 | 0.996 | 6.73 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 24.43333 d | 17830 | 0.906 | 6.685 | 2 | candidate (single event: one transit carries 87% of the SNR²) |
| 20.93662 d | 13790 | 0.966 | 6.669 | 3 | candidate (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (22322 and 8902 ppm): an eclipsing binary at 41.8732 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-809 b subtracted; 64,588 points over 1459.45 d, white noise 278.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.7238 d | 152.8 | 1.21 | 6.329 | 31 | candidate |
| 24.43803 d | 126.4 | 2.04 | 6.199 | 56 | candidate |
| 12.21918 d | 90.73 | 1.9 | 6.098 | 111 | alias |
| 36.65716 d | 155.6 | 1.92 | 6.089 | 38 | candidate |
| 99.90836 d | 231.5 | 2.44 | 6.035 | 13 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

