# Kepler-984

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272837755 | 9 | 30 min, 2 min | 127,350 | 2458683 to 2460559 |
| Kepler | kplr009662811 | 15 | 29 min | 52,201 | 2454954 to 2456424 |

## Kepler-984 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | 25 | 8.96 | 0.02122 +0.00032 −0.00034 | 89.86 +0.09 −0.13 | 0.136 +0.123 −0.091 | 55.03 +0.82 −1.18 | 6.022 +0.075 −0.068 | 450 +14 −14 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 25 times over 3.8 yr; T0 2455616.203836 ± 0.002190, P 43.03453007 ± 2.5e-4 d; χ²ᵣ 3.189, scatter 16.95 min (median error 8.96 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 75490 ± 44500 ms/yr (ΔBIC -5.973).

![O − C of Kepler-984 b](figures/Kepler-984_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the amplitude is not measured: K < 4309 m/s, mass < 75.98 M Jup (95%), e held.

![Kepler-984 b folded, Kepler](figures/Kepler-984_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-984 b subtracted; 126,811 points over 1875.84 d, white noise 6575 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.90777 d | 2350 | 3.54 | 6.46 | 5 | unstable |
| 94.89261 d | 4416 | 3.24 | 5.965 | 2 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (3470 and 10547 ppm): an eclipsing binary at 189.7852 d?) |
| 70.13842 d | 4448 | 2.98 | 5.767 | 3 | candidate (single event: one transit carries 57% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (3568 and 10459 ppm): an eclipsing binary at 140.2768 d?) |
| 11.92354 d | 1770 | 1.26 | 5.636 | 17 | candidate |
| 49.79301 d | 2984 | 3.01 | 5.584 | 3 | candidate (odd/even depths differ by 3.2σ; odd/even depths differ by 3.5σ (2552 and 10877 ppm): an eclipsing binary at 99.5860 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-984 b subtracted; 52,016 points over 1470.42 d, white noise 134.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.92222 d | 150.4 | 2.27 | 7.468 | 13 | alias |
| 21.24048 d | 56.49 | 3.43 | 6.737 | 49 | candidate |
| 31.65284 d | 81.87 | 2.11 | 6.384 | 35 | candidate |
| 55.12865 d | 132.2 | 1.22 | 5.938 | 13 | candidate (one transit deviates (epoch 2, 4.1σ; another planet's transit or a gap's edge?)) |
| 31.05186 d | 74.94 | 2.05 | 5.789 | 35 | alias (one transit deviates (epoch 2, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

